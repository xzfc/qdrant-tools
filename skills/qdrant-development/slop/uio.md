# `universal_io`

Universal I/O (UIO): the storage-backend abstraction in `lib/common/common/src/universal_io/`.

Read [../core-uio.md] first: it owns the design rationale (zero-cost in-RAM mmap, `AccessPattern` as a type parameter, `Cow` results, batched reads as the primary path) and the batching code conventions.
This doc is the inventory: traits, read APIs, backends, wrappers, and how far the codebase is migrated.
Serverless flows built on top (append-only formats, `CachedFs`-driven live reload of segments) are in [serverless.md].

Sections marked *snapshot* list callsites and types that change often; re-grep before relying on them.

## Contents

- Module map
- Traits
- Reading: pipelines, cache control and reload
- Opening
- Writing and appending
- Async surface and `CachedFs`
- Wrappers
- Backends
- Migration status (*snapshot*)

## Module map

Under `lib/common/common/src/universal_io/`:

| Path | Contents |
|---|---|
| `traits/` | All traits; `traits/mod.rs` also defines `Item` (`bytemuck::Pod + Send`) and `UserData` (any `Debug`). |
| `types.rs` | `OpenOptions`, `Populate`, `ReadRange`, `ReadBytesItem`, `ListedFile`, `UniversalKind`, `Flusher`, `PreloadFuture`, `read_*_via`. |
| `error.rs` | `UniversalIoError`, `UioResult`, helper traits `OkNotFound`, `IsNotFound`, `OkUnchanged`. |
| `mmap/`, `io_uring/`, `simple_disk_cache/`, `disk_cache/` | In-crate backends, see [Backends](#backends). |
| `cached_fs/` | `CachedFs<Fs>` (listing snapshot + prefetched opens), `FileInfo`. |
| `wrappers/` | `ReadOnly`, `TypedStorage`, `StoredStruct`, `SliceBufferedUpdateWrapper`; `wrapped_pipeline.rs` is the pipeline shared by transparent wrappers. |
| `oneshot.rs` | `OneshotFile<S>`: open for one sequential read, `clear_ram_cache` on drop. |
| `sorted_block_index.rs` | `SortedBlockIndex<T>`: optional sidecar holding the first element of every 16 KiB block of a sorted on-disk array, so a lookup is one block read instead of a binary search over the file. |
| `op_stats.rs` | `OpStats`: per-operation counters and latency histogram, reused by metering layers (e.g. `lib/common/io_bridge/src/stats.rs`). |
| `local_file_ops.rs` | Local-filesystem helpers shared by local backends (listing, vectored appends). |
| `conformance.rs` | `run_append_conformance`: the `UniversalAppend` contract suite, under the `testing` feature so backend packages can run it. |

## Traits

File handles:

- `UniversalRead` — per-file read handle.
  Required: `read_bytes`, `len`, `live_reload`, `populate`, `populate_auto`, `will_need`, `clear_ram_cache`, `kind`.
  Associated types: `Fs`, `ReadPipeline<'file, U>`.
- `UniversalFlush` — `flusher() -> Flusher`. Shared by both mutation capabilities.
- `UniversalWrite: UniversalRead<Fs: UniversalWriteFs> + UniversalFlush` — `write`, `write_batch`, `write_multi` into existing bytes. Writing past EOF fails.
- `UniversalAppend: UniversalRead<Fs: UniversalWriteFs<AppendFile = Self>> + UniversalFlush` — `append(offset, data)`, `append_batch`.
  Independent of `UniversalWrite`: object stores can append but not overwrite.
  Full contract in `traits/append.rs`.
- `UniversalReadAsync: UniversalRead` — `read_bytes_async`, `populate_range_async`, `read_from_into_async` (streams a file tail into a `ChunkSink`).

Filesystems:

- `UniversalReadFs` — `from_context(ContextConfig)`, `list_files`, `prefix_list_files`, `exists`, `open(path, OpenOptions, OpenExtra)`.
  `Clone + Send + Sync + 'static`, cheap to clone.
  Associated types: `File`, `OpenExtra`, `ContextConfig`.
- `UniversalWriteFs: UniversalReadFs` — `create`, `create_dir`, `remove`, `remove_dir`, `atomic_save`, `open_append`.
  Associated type `AppendFile: UniversalAppend`.
- `UniversalReadFsAsync` — `open_async`, `list_files_async`, `prefix_list_files_async`, `select_files_async`.
  Futures must not depend on an ambient runtime.
- `UniversalWriteFsAsync` — `create_dir_async`, `atomic_save_async`, `remove_async`.
- `UniversalAppendFs` — blanket alias: `UniversalReadFsAsync` + `UniversalWriteFs` whose `AppendFile` is its `File`.
- `CachedReadFs: UniversalReadFsAsync` — listing snapshot and prefetch pool. Only implementation: `CachedFs`.

Pinning is one-way:

- `UniversalRead::Fs` names the canonical filesystem: `<S::Fs as UniversalReadFs>::File == S`.
- `UniversalReadFs::File` is not pinned back: `CachedFs<Fs>` opens `Fs::File`, so several filesystems produce the same file type.
- Therefore accept `fs: &impl UniversalReadFs<File = S>` (or `UniversalAppendFs<AppendFile = S>`), not `&S::Fs`; otherwise callers cannot pass a `CachedFs`.

Which bound to use:

- Read-only component: `S: UniversalRead`, opened through `&impl UniversalReadFs<File = S>`.
- In-place mutable component (regular segment, mmap-style): `S: UniversalWrite`.
- Append-only component (serverless): `S: UniversalAppend`, filesystem `UniversalAppendFs`. Never require `UniversalWrite` here.
- Staging prefetches or live preload: `Fs: CachedReadFs<File = S>`.
- `lib/segment` code that needs a backend-specific branch: `UniversalReadExt` in `lib/segment/src/index/universal_io.rs`. `ReadOnlySegment<S>` requires it.

When adding a provided method to a `Universal*` trait, forward it in `wrappers/*` (each trait carries this reminder).

## Reading

| Need | API |
|---|---|
| One range | `read::<P, T>(ReadRange, P) -> Cow<[T]>` |
| Raw bytes with explicit alignment | `read_bytes::<P>(Range<u64>, P, align) -> ACow` |
| Whole file | `read_whole::<T>()`; backends override it to avoid a separate `len()` round-trip |
| Many ranges, callback | `read_batch::<P, T, U, E>(iter of (U, ReadRange), P, FnMut(U, &[T]) -> Result<(), E>)`, `E: From<UniversalIoError>` |
| Many ranges, iterator | `read_iter::<P, T, U>(…) -> iter of UioResult<(U, Cow<[T]>)>` |
| Many byte ranges, per-item alignment | `read_bytes_iter::<P, U>(iter of ReadBytesItem<U>)` |
| Custom scheduling, stateful readers | `S::ReadPipeline` or `OwnedPipeline` |

- `ReadRange { byte_offset, length }`: offset in bytes, `length` in elements of `T`.
  Helpers: `ReadRange::one`, `clamp::<T>`, `iter_autochunks::<T>` (16 KiB chunks).
- Batched results may complete out of order; `U` is how the caller correlates them.
  Pass the real target as `U`, not an index (see [../core-uio.md]).
- The default batched bodies keep the pipeline full while `can_schedule()` and yield whatever `wait()` returns.
  `MmapFile` overrides `read_batch`/`read_iter` with direct slicing, so batching costs nothing on mmap.
- Results are `Cow::Borrowed` on backends that read from a mapping (mmap, disk-cache mirror) and owned elsewhere; don't assume either.
- `tools/ast-grep/rules/no-default-batch-methods.yml`: a `*batch*` method in a trait whose name doesn't contain `Universal` must not have a default body.
  Put a fallback in a `default_*` free function and call it explicitly.
  The `Universal*` traits are exempt and keep their default bodies.

### Pipelines

`traits/pipeline.rs`.

- `ReadPipeline<'file, U>`: `new`, `can_schedule`, `schedule::<P>(u, &file, byte_range, align)`, `schedule_whole(u, &file, from)`, `wait`, `wait_bytemuck`.
  Scheduling when full returns `QueueIsFull`.
- `'file` bounds borrowed results; on owned-buffer backends it only keeps the file alive while reads are in flight.
- `OwnedPipeline<R, U>` owns a boxed file, for storing a pipeline in a long-lived struct.
  It holds the only self-referential `unsafe` in UIO.
- Direct pipeline users (*snapshot*):
  - `lib/blobstore/src/blobstore/gridstore/pages.rs`, `lib/blobstore/src/blobstore/logstore/page.rs`, `lib/blobstore/src/tracker/`;
  - `lib/segment/src/vector_storage/chunked_vectors/read_only/read_ops.rs`;
  - `lib/common/common/src/persisted_hashmap/uio/random_reader.rs`.

### Cache control and reload

- `populate()` warms the RAM cache.
  `Populate::to_bool::<S>()` resolves `Populate::Auto` through `S::populate_auto()` (`false` for `MmapFile`).
- `will_need(byte_ranges)`: hint that ranges are about to be read.
  `MmapFile` issues `madvise(WILLNEED)` only when not populated and the thread has been faulting.
- `clear_ram_cache()`: evict. `OneshotFile` calls it on drop, `read_whole_via` after its callback.
- `live_reload(&mut self)`: pick up growth of an append-only file; may be a no-op.
  Some doc comments in `traits/read.rs` still call it `reopen`.
- `live_preload(get_file_info)`: stage the next reload's fetch without waiting on it and return a future for it.
  Default no-op; `DiskCache` and `CachedBlobFile` override it, wrappers forward it.
- After an `append`, other handles to the file (clones included) must `live_reload` before reading the new bytes; for mmap, reading without it is UB (`traits/append.rs`).

## Opening

- `OpenOptions { writeable, need_sequential, populate, advice }`: deliberately no `Default`.
  `new_for_test()` exists for tests; `for_append()` forces `writeable`.
- `Populate`: `Auto` (the `Default`), `No`, `Blocking`, `PreferBackground`, `Partial(ReadRange)`.
  `From<bool>`; `or_partial(range)` turns `Auto`/`No` into `Partial`.
- `OpenExtra` (`Default + Debug`): generic callers pass `Default::default()` and chain `with_prevent_caching` (`O_DIRECT` on io_uring, no-op elsewhere), `with_known_len`, `with_known_etag`.
  `()` implements it.
- `UniversalKind` (from `S::kind()`): `Mmap`, `IoUring`, `DiskCache`, `SimpleDiskCache`, `CachedBlob`, `S3`, `Gcs`, `Azure`, `UioGrpc`.
  Predicates: `is_in_ram_or_mmap`, `appends_atomically`, `can_be_async`.
  `IoBackend::from_universal_kind` in `lib/segment/src/types.rs` maps it to the segment-level backend enum.
- Whole small files (configs, metadata): `read_whole_via(fs, path, cb)`, `read_json_via`, `read_bin_via` in `types.rs`.
  They read once, then clear the cache.
- One-shot full reads: `OneshotFile::open(fs, path)`; `OneshotFile::preopen(cached_fs, path)` schedules a background prefetch first.

## Writing and appending

- `UniversalWrite` implementations: `MmapFile`, `IoUringFile`.
- `UniversalAppend` implementations: `MmapFile`, `IoUringFile`, `CachedBlobFile`.
  `BlobFile` deliberately has none: object-store appends go through `CachedBlobFile`, which tracks the etag.
- The `append` offset is a compare-and-swap token: it must equal the current EOF, otherwise `AppendOffsetConflict` and nothing is written.
  Retrying at the same offset is safe.
- Durability: local backends need the flusher to run; object stores (including `CachedBlobFile`, whose flusher is a no-op) are durable when `append` returns `Ok`.
  `UniversalKind::appends_atomically()` is true for `S3`, `Gcs`, `Azure`, `CachedBlob`: a local file can be left with a partial append on a crash.
- `UniversalWriteFs` implementations: `MmapFs`, `IoUringFs`, `CachedFs<Fs>` (passthrough), `CachedBlobFs`.
  Read-only at the type level: `DiskCacheFs`, `BlockCacheFs`, `ReadOnlyFs`, `BlobFs`.
- `UniversalAppendFs` requires `UniversalReadFsAsync`, so `IoUringFs` is not one.
  `MmapFs`, `CachedBlobFs`, and `CachedFs` over either are.

## Async surface and `CachedFs`

- `UniversalReadAsync` / `UniversalReadFsAsync` implementations: `MmapFile`/`MmapFs` (trivial), `DiskCache`/`DiskCacheFs`, `BlobFile`/`BlobFs`, `CachedBlobFile`/`CachedBlobFs`, and `ReadOnly`/`ReadOnlyFs` and `CachedFs` when the inner one is.
  io_uring and the block cache have none.
- `UniversalWriteFsAsync`: `MmapFs`, `CachedBlobFs`.
- `CachedFs<Fs>` (`cached_fs/mod.rs`), through `CachedReadFs` (`traits/file_ops.rs`):
  - passthrough until `cache_file_info()` takes a listing snapshot;
  - after that, listing and existence checks are answered from the snapshot, and opens of unlisted paths fail with `NotFound` locally, so probing for optional files is free;
  - `schedule_open` / `schedule_open_with` park a background open; a later `open` of that path consumes it;
  - `reschedule_open` makes the next `open` fail with `UnchangedOpen` if the file's `FileInfo` didn't change between snapshots;
  - `wait_all`, `prefetch_error`, `discard_prefetched`, `rotate_cache_file_info`, `is_file_unchanged`;
  - the write side forwards to the inner filesystem.
- `LiveReload` trait (`lib/segment/src/common/live_reload.rs`): `live_preload<Fs: CachedReadFs<File = Self::File>>` + `live_reload` for read-only stores.
  How segments drive it: [serverless.md].

## Wrappers

`wrappers/`, re-exported from `universal_io`.

- `ReadOnly<S>` — `UniversalRead` without write capability.
  Open with `ReadOnly::open(&impl UniversalReadFs<File = S>, …)`.
  `ReadOnlyFs<F>` exists to satisfy `Fs` pinning and has no `UniversalWriteFs`.
- `TypedStorage<S, T>` — fixes the element type; inherent `read`/`read_batch`/`read_iter`/`read_whole`/`len`/`will_need`, plus `write`/`flusher`/`append` when `S` supports them.
  Not itself a `UniversalRead`.
- `StoredStruct<S: UniversalWrite, T>` — a single persisted `T` kept as an in-memory copy (`Deref`/`DerefMut`), rewritten whole on flush.
- `SliceBufferedUpdateWrapper<S: UniversalWrite, T>` — buffers `set(index, value)` until the flusher runs. The file must not grow.

## Backends

| Handle / filesystem | `kind()` | Location | Notes |
|---|---|---|---|
| `MmapFile` / `MmapFs` | `Mmap` | `universal_io/mmap/` | Read, write, append; trivial async impls. |
| `IoUringFile` / `IoUringFs` | `IoUring` | `universal_io/io_uring/` (Linux) | Read, write, append; no async. `IoUringOpenExtra`. `is_io_uring_supported()` probes the kernel. |
| `DiskCache<R>` / `DiskCacheFs<R>` | `SimpleDiskCache` | `universal_io/simple_disk_cache/` | Lazily populated local mirror of an append-only remote `R: DiskCacheRemote`, in 16 KiB blocks. Read-only; assumes the remote's existing bytes never change. |
| `CachedSlice` / `BlockCacheFs` | `DiskCache` | `universal_io/disk_cache/` | Block cache; `dead_code` outside tests and the `testing` feature. |
| `BlobFile<A>` / `BlobFs<A>` | `A::kind()` | `lib/common/io_bridge/src/` | Sync wrapper over an async `A: AsyncRead` run on a `BridgeRuntime`; batched reads run concurrently. |
| `CachedBlobFile<A>` / `CachedBlobFs<A>` | `CachedBlob` | `lib/common/io_bridge/src/cached/` | Reads through a `DiskCache<BlobFile<A>>` mirror, appends to the remote. The append-capable object-store handle. |
| `ObjectStoreSource<S>` (an `AsyncRead`) | `S3`, `Gcs`, `Azure` | `lib/common/io_bridge_object_store/` | `object_store` backends; per-store append strategies in `append/`. |
| `UioGrpcFile` / `UioGrpcFs` (`BlobFile`/`BlobFs` over `UioGrpcSource`) | `UioGrpc` | `lib/common/io_bridge_uio_grpc/`, client in `lib/uio-grpc-client/` | Read-only access to a peer's shard files over the `StorageRead` gRPC service. |
| `LocalSource` (an `AsyncRead`) | `S3` | `lib/common/io_bridge/src/local_source.rs` | Local files behind `BlobFile`; used by `ColdFile = DiskCache<BlobFile<LocalSource>>` in `lib/segment/src/fixtures/cold_fs_fixtures.rs`. |

Server side of `StorageRead`: `StorageReadService<S>` in `src/tonic/api/storage_read_api/`, instantiated in `src/tonic/mod.rs` with `IoUringFile` on Linux and `MmapFile` elsewhere.

## Migration status (*snapshot*)

Generic and instantiated with non-mmap backends:

- Serverless read path: `ReadOnlySegment<S>` (`lib/segment/src/segment/read_only/`), `ReadOnlyEdgeShard<S>` (`lib/edge/src/read_only/`).
  Instantiated with `MmapFile` (`lib/edge/src/read_only/lifecycle.rs`) and `DiskCache<BlobFile<A>>` (`lib/edge/tools/shard_query/`).
- Serverless write path: `AppendableSegment<Fs>`, `UpdateOnlyEdgeShard<Fs>` (`Fs: UniversalAppendFs`), `LookupSegment<Fs>` (wraps `CachedFs<Fs>`).
  Instantiated with `MmapFs` (`lib/edge/src/update_only/lifecycle.rs`) and `CachedBlobFs<A>` (`lib/edge/tools/shard_update/`).
- Regular segments, io_uring opt-in with fallback to mmap:
  - `VectorStorageEnum::DenseUring`, `DenseUringByte`, `DenseUringHalf`, `DenseTurboUring` (`lib/segment/src/vector_storage/vector_storage_base.rs`);
  - `PayloadStorageEnum::IoUring` (`lib/segment/src/payload_storage/payload_storage_enum.rs`);
  - HNSW `HnswGraph::Batched` over `HnswLinksStorage` (`IoUringFile` on Linux) in `lib/segment/src/index/hnsw_index/graph.rs`;
  - gate for payload storage and HNSW: `use_io_uring` in `lib/segment/src/common/io_uring.rs` (feature flag, node-wide `IoUringMode`, cold memory).

Generic in the type, pinned to `MmapFile` where the regular segment instantiates it:

- `IdTrackerEnum` (`lib/segment/src/id_tracker/id_tracker_base/tracker_enum.rs`): `ImmutableIdTracker<MmapFile>`, `DiskIdTracker<MmapFile>`.
- Field indexes: `GeoIndex::OnDisk`, `FullTextIndex::OnDisk`; `type Flags = RoaringFlags<MmapFile>` in bool/null indexes; many index structs default `S = MmapFile`.
- `VectorIndexEnum::SparseCompressedMmap*` hold `InvertedIndexCompressedMmap<_, MmapFile>` (`lib/segment/src/index/vector_index_base.rs`).
- Quantized vectors: `type ReadFile = MmapFile` in `lib/segment/src/vector_storage/quantized/quantized_vectors.rs`.
- Appendable storages: `ChunkedVectors<T, MmapFile>` (appendable dense and multi-dense), `QuantizedChunkedStorage<MmapFile>` (appendable turbo).
- `Blobstore<V, S = MmapFile>` (`lib/blobstore/src/blobstore/mod.rs`); `MmapSparseVectorStorage` uses the default.
- `ConditionCheckerEnum` (`lib/segment/src/index/condition_checker/enum.rs`) has statically dispatched `*RoMmap` variants for `MmapFile`; `UniversalReadExt` routes `DiskCache` and `BlobFile` to boxed `Dyn`/`DynCold` checkers.

Batched readers (`read_batch`, `read_iter`, `read_bytes_iter`, or `will_need` hints):

- Dense vectors: `lib/segment/src/vector_storage/dense/immutable_dense_vectors.rs`.
- Quantized: `lib/segment/src/vector_storage/quantized/quantized_storage.rs`, `.../quantized_multivector_storage/offsets.rs`.
- HNSW links: `lib/segment/src/index/hnsw_index/graph_links/links_file.rs`.
- Disk id tracker: `lib/segment/src/id_tracker/disk_id_tracker/reader/lookup.rs`, `.../read_only/versions.rs`.
- Full-text: `.../full_text_index/inverted_index/on_disk_inverted_index/on_disk_postings.rs`, `.../inverted_index/term_frequencies.rs`.
- Geo: `.../geo_index/on_disk_geo_index/lifecycle.rs`, `.../geo_index/immutable_geo_index/lifecycle.rs`.
- Point-to-values: `lib/segment/src/index/field_index/on_disk_point_to_values.rs`.
- Sparse inverted index: `lib/sparse/src/index/inverted_index/inverted_index_compressed_mmap.rs`.
- Pipeline users listed under [Pipelines](#pipelines).

Anything else that loops over keys calling `read()` is a conversion candidate: grep for `.read(` / `.read::<` in the component.
