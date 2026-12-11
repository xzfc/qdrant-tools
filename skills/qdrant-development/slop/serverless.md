# Serverless

Serverless is not a separate binary in this repo.
It is Qdrant Core and Qdrant Edge switched by one feature flag into append-only storage formats that remote IO can handle, plus read-only, update-only and delete-only shard types that operate on those formats.
The serving binary lives outside this repo (`lib/inference` refers to it as `qdrant-serverless`).

WIP. No back compat, no migrations.

Read [../core-uio.md] first.
UIO traits and backends: [uio.md].
Metering and serverless billing rules: [../core-ambient.md].
This doc covers only what serverless adds on top.

## Contents

- Why it looks the way it does
- The switch
- Rules for new code
- Process roles
- Segment manifest
- Formats
- Versioned deletes
- Deferred points
- Read path: `ReadOnlySegment`, `ReadOnlyEdgeShard`, `LoadProfile`
- Write path: segment level, `UpdateOnlyEdgeShard`, `DeleteOnlyEdgeShard`
- IO backends
- Tools
- Testing
- Known gaps

## Why it looks the way it does

Object stores (S3/GCS/Azure) are not filesystems:

- Existing bytes can never be rewritten; a file is appended to, or replaced whole.
- Preallocate-and-fill-later does not work.
- Every read is a network round-trip, so per-file `exists`/`len` probes and unbatched `read()` are cost-prohibitive.
- Appends per object are capped, so both file count and per-file append count must be bounded.
- Processes are short-lived: a reader may be spawned for exactly one request, then die.
- Readers and writers are separate processes that cannot lock each other out.

Everything below is a consequence: append-only formats, batched reads, cold-by-default loading, and ordering by versions instead of locks.

## The switch

`lib/common/common/src/flags.rs`.

`FeatureFlags::serverless_compatible` is a private field.
Two ways to set it:

- deserialize `{ "serverless_compatible": true }` — the config-file route, used by the tools and most tests;
- `FeatureFlags::enable_serverless_compatible()` — used by the `model_testing` binary.

Read it back with `common::flags::feature_flags().serverless_compatible()`.

`init_feature_flags` normalizes the flags; normalization makes the switch imply six public flags:

| Flag | Effect | Set by `all: true`? |
|---|---|---|
| `write_segment_manifest` | shard writes `segments_manifest.json`, so readers discover segments without listing | yes |
| `append_only_mutations` | in-place point mutations become clone-and-tombstone appends | no |
| `compact_bitmask` | write-once bitmasks persist as `StoredBitmask`, not raw dense bitslices | yes |
| `append_only_storages` | Blobstore-backed storages are created in Logstore mode; normalization also forces `append_only_mutations` | no |
| `compact_logstore_tracker` | optimizer-built (non-appendable) segments store the payload Logstore tracker compacted, read whole into RAM | no |
| `versioned_deletes` | deletes record their version (formats older readers cannot parse) | no |

Besides the six flags, some creation paths check `serverless_compatible()` directly:

- `FlagsMode` picks the compact flags format.
- The id-tracker versions file uses its compact format.
- The id tracker of a non-appendable segment defaults to `cold` placement.

Traps:

- `all: true` is on in dev and e2e configs, so it deliberately leaves out everything that changes mutation semantics or the persisted format.
  It does not imply `serverless_compatible`, but does set `write_segment_manifest` and `compact_bitmask`.
- Flags are process-global and first-init-wins; a second `init_feature_flags` only logs a warning.

## Rules for new code

- Gate on the flag at **creation**; **detect** the format at open.
  An open path never depends on the flag, and both formats stay readable.
- Give each format distinct filenames, so a wrong-format open fails as "not this format" instead of misparsing.
  Error out when both formats' files are present, as `FlagsMode::detect` in `lib/segment/src/common/flags/mode.rs` does.
- Never rewrite bytes: append, or replace the whole file atomically.
- Bound file count and per-file append count. Logstore's page rollover is the model.
- One listing over many `exists`; one batched read over many `read()`; `read_whole` over `len` + `read`.
- On remote paths, detect a format by attempting each open rather than probing names.
  Reference: `ReadOnlyIdTrackerEnum::detect_and_load` in `lib/segment/src/id_tracker/id_tracker_base/read_only_tracker_enum.rs`.
  (`FlagsMode::detect` probes with `exists`; it is not an example of this rule.)
- Assume the process dies after one request: no background warmup, no state that must outlive the call.
- Assume readers, writers and rebuilders are separate processes that observe each other's writes in any order.
  Ordering comes from point versions and delete versions, not locks.
- Keep the restricted types parallel to their read-write counterparts:
  - `Segment` ↔ `ReadOnlySegment` ↔ `LookupSegment` / `TrackerLookup`;
  - `EdgeShard` ↔ `ReadOnlyEdgeShard` ↔ `UpdateOnlyEdgeShard` ↔ `DeleteOnlyEdgeShard`.
- The zero-cost rules in [../core-uio.md] still bind.

## Process roles

Several mutually unaware processes touch one shard directory.

| Role | Type | Writes |
|---|---|---|
| Leader | `EdgeShard` (`lib/edge/src/edge_shard/`) or Core `LocalShard` | WAL, segments, manifest |
| Updater | `UpdateOnlyEdgeShard` (`lib/edge/src/update_only/`) | appends + versioned tombstones, no WAL |
| Deleter | `DeleteOnlyEdgeShard` (`lib/edge/src/delete_only/`) | versioned deletes of outdated copies |
| Reader | `ReadOnlyEdgeShard` (`lib/edge/src/read_only/`) | nothing |
| Rebuilder / indexer | out-of-process, **not in this repo** | claims segments via the manifest (`Optimizing`, `Retiring`) |

The read-only, update-only and delete-only shards compile only with the `serverless` cargo feature of `lib/edge`.
The published `qdrant-edge` package never enables it.

## Segment manifest

`lib/shard/src/segment_manifest.rs`; file `segments_manifest.json`, sitting next to (not inside) `segments/`.
Path helpers in `lib/shard/src/files/mod.rs`.
With `write_segment_manifest` on, the segment holder (`lib/shard/src/segment_holder/`) rebuilds and saves it on segment-set changes.

A flat map from segment UUID to state:

| State | Readable (`is_usable`) | Append target (`is_writable`) | Written by |
|---|---|---|---|
| `Active` | yes | yes | the shard (the only state it writes) |
| `UnderConstruction` | no | no | reserved |
| `Optimizing { holder, lease_until }` | yes: still live, still takes deletes until the swap | no: appends would be lost at the swap | out-of-process optimizer; a lease |
| `Retiring { retired_at }` | no | no | out-of-process optimizer; removal waits out a grace period from `retired_at` |

- Rebuilding the manifest from the holder preserves optimizer marks (`Optimizing`/`Retiring`) via `SegmentsManifest::preserving`; marks of segments that left the holder are dropped.
- Data-carrying states are stored as tagged objects.

**Reader contract: the manifest is superset-biased.**

- It may list a segment that is not yet finalized, and one already deleted from disk.
- Over-listing is safe (point versioning resolves it); under-listing a live segment would lose data, and the writer's ordering prevents that.
- `ReadOnlyEdgeShard` skips a listed segment only when opening it fails with not-found, and picks it up on a later reload.
  Any other failure fails the open or reload: a shard never serves a subset of its segments (`lib/edge/src/read_only/load.rs`).
- Writers treat every load failure as an error (see "Write path").

## Formats

Selected at creation from the flags, detected on open from disk.

| Component | Dedicated | Serverless | Where |
|---|---|---|---|
| Blob KV store (payload storage, appendable field indexes, sparse vectors) | `Gridstore`: mmap, preallocated pages, in-place block reuse | `Logstore`: values packed back to back, page rollover bounds appends per file, flush is one append per file | `lib/blobstore/` and its `readme.md` |
| Logstore tracker of a built payload storage | per-value lookups | compact, read whole into RAM (`compact_logstore_tracker`) | `lib/segment/src/segment_constructor/segment_builder.rs` |
| Flags (`Vec<bool>`-alikes) | `DynamicStoredFlags`: mmap, buffered in-place writes | `CompactStoredFlags`: RAM-resident, whole-file rewrite on flush | `lib/segment/src/common/flags/` |
| Write-once bitmasks | raw dense bitslice | `StoredBitmask`: roaring or dense, whichever is smaller; replaced atomically | `lib/common/common/src/stored_bitmask/` |
| Id tracker of a non-appendable segment | default `pinned`: immutable tracker, mapping in RAM | default `cold`: `DiskIdTracker`, mapping stays on disk | `id_tracker_memory_placement`, `lib/segment/src/id_tracker/disk_id_tracker/` |
| Id-tracker versions | flat file, updated in place | compact file, replaced whole on flush | `lib/segment/src/id_tracker/disk_id_tracker/versions_file.rs` |
| Deletes | plain entries; immutable segments set mask bits | versioned entries; immutable and disk segments append to `id_tracker.deletes` | `lib/segment/src/id_tracker/delete_versions/` |
| Point mutation | in place | clone-and-tombstone append | `Segment::is_append_only`, `lib/segment/src/segment/entry.rs` |

**Tombstone-only deletion.**
`Segment::is_append_only_delete()` deliberately does not require an appendable segment.
A delete drops the point from the id tracker and leaves payload rows and field indexes alone.
Clearing them would mutate committed state of an offset that stays visible until the id-tracker drop is flushed, so a follower reloading in that window would see the point alive with an empty payload.

## Versioned deletes

`lib/segment/src/id_tracker/delete_versions/`.

The problem: the updater moves a point by storing a new copy in the write target and deleting the old copy in its source segment.
A follower may observe these two writes in either order; applying the delete first would serve neither copy.

- Every delete records the version of the batch that wrote it (`DeleteVersioning::Versioned`, from `versioned_deletes`).
- The updater publishes a **waterline**: the newest version whose writes are all durable and stored in manifest-listed segments.
- A follower opened with a waterline (`ReadOnlyOpenOptions::waterline`) uses `DeleteGating::Held { gate }`:
  - versioned deletes above the gate are held;
  - unversioned deletes (mask, plain log entries) apply immediately.
- The gate rises only after a complete reload (converged, every listed segment held and reloaded); then held deletes it covers are released in every segment.
- A gated follower keeps segments the manifest no longer lists until a complete reload drops them.
- Version-recording writers never set a mask bit after build, or a delete could reach a gated reader unversioned.

## Deferred points

Slots of an appendable segment past the deferred-points threshold hold **deferred** points: invisible to readers until a rebuild indexes them.
The threshold is in KB, like the indexing threshold.

- The updater takes the threshold at open; when a point lands deferred, its older copies in other segments stay visible ("shadowed") instead of being retired.
- Readers get it via `LoadProfile::with_deferred_points_threshold_kb`, since a segment does not record it.
- Once a rebuild publishes the newer copy, `DeleteOnlyEdgeShard` removes the outdated copies.

## Read path

### `ReadOnlySegment<S>` — `lib/segment/src/segment/read_only/`

Read-only counterpart of `Segment`, generic over the UIO backend.

- `reload_fs` holds the `CachedFs` from open, so each reload re-snapshots the listing and compares it against the previous one.
- `pending_reload` holds the id-tracker delta drained but not yet applied everywhere.
  Draining advances tracker state and cannot be replayed, so a partial failure parks the delta and the next reload replays the union.
  Components never drift out of sync.
- A reload runs in phases:
  1. Config reload (`config_reload_diff` under shared access, `apply_config_reload` under exclusive) picks up added or dropped vectors and field indexes.
     It runs first, so files the leader wiped are dropped before the point delta looks for them.
  2. `live_preload` (shared access) schedules every fetch and drives it to completion; any failed fetch skips the reload.
  3. `live_reload` (exclusive access, no IO waits) applies the delta; inserts are published to readers last.
- Component trait: `LiveReload` in `lib/segment/src/common/live_reload.rs`:
  - `live_preload` stages reopens and prefetches;
  - `live_reload(fs, deleted_points, new_points)` folds them in;
  - `apply_deletions` is the IO-free deletion half, used when held deletes are released.

### `ReadOnlyEdgeShard<S>` — `lib/edge/src/read_only/`

Opens the leader's directory and never writes: no WAL, no optimization, no segment creation.

- `open` discovers segments via `ManifestSegmentEnumerator`, reading the manifest over any `UniversalReadFs`; a missing manifest is an error.
  Other enumerators are injectable only inside the crate, for tests.
- The initial load is a live reload over an empty shard; `open` never returns a partially loaded shard.
- `live_reload()` / `live_reload_up_to(waterline)` are **caller-driven**; the host owns the cadence.
  Eventually consistent: a point appears once the leader flushed it and a reload ran.
  - Reloads are serialized.
  - A reload adds new segments before dropping removed ones, so points migrated by an optimization never disappear.
  - If a segment vanishes mid-reload, the reload checks a fresh manifest read and retries (bounded) when the segment is gone from it; the result is `LiveReloadOutcome::{Complete, ManifestChanged}`.
  - A segment whose reload fails after a successful preload is reopened in place.
- Config is derived from the segments; a follower has no `edge_config.json`.
  `ReadOnlyOpenOptions::config` overrides tunables at open only.
- `ReadOnlyEdgeShardPools` takes caller-owned search and load pools, shareable across shards.

### `LoadProfile` — `lib/segment/src/data_types/load_profile.rs`

The cold-start optimization: a follower opened for **one known request** does not warm what that request cannot touch.
Built from the request before open (`for_search` / `for_scroll` / `for_retrieve`, combined with `merge`), then threaded into per-component `preopen`/`open`, where it overrides the config-derived `Populate`.

- It only **demotes**, never disables: every request still works, just colder.
- All per-component placement decisions live in that one file.
- Mutable (appendable) components ignore it.
- It also applies to segments discovered by later reloads.

## Write path

### Segment level — `lib/segment/src/segment/update_only/`

A batch splits into a read phase and a write phase, each with its own types:

- `LookupSegment` — read phase. Every segment of the shard opens as one, cold.
  It opens only the id tracker, payload storage and vector storages; no vector index, quantized vectors or payload index, so on a remote backend those files are never fetched.
- `TrackerLookup` — a `LookupSegment` without storages, for the delete-only shard.
- `AppendableSegment` / `DeleteOnlySegment`, united by `UpdateOnlySegmentEnum` — write phase, one per segment.
- The phases meet at `WriterIdTrackerState`, taken from the lookup's last read, so the writer re-reads nothing.

### `UpdateOnlyEdgeShard<Fs>` — `lib/edge/src/update_only/`

A batch writer with no WAL, no optimizers and no `EdgeConfig`: the write target's segment config is the schema.

- The batch is **folded before it is applied** (`batch/plan.rs`): one entry per point, in first-touched order.
  A point is read at most once and written at most once.
- `apply.rs` runs batched passes over the whole point set (locate, resolve, materialize, append), so cost scales with points touched, not operations.
- The batch version is its highest operation number; every delete records it.
  - Re-applying a batch skips points already carrying its version, so replay is a no-op.
  - The caller publishes the version as its cursor (waterline) only after apply returns.
- `apply_batch*` consumes the writer and hands it back on success; on error the writer is lost, open a fresh one.
  `apply_batch_checked` hands it back when the check refuses a point or an error happens before the first write.
- `preview_batch` shares the resolution path and writes nothing.
- **At most one write target** (`write_target() -> Option<Uuid>`): an appendable segment the manifest marks writable (`Active`).
- **A segment that fails to load is an error, not a skip**: a writer that missed one would resolve a point against a stale copy, or duplicate it.
  Note the deliberate asymmetry with the read path, which skips not-found segments.
- Rejected, because the writer cannot resolve them without payload indexes or filters:
  - filter-selected operations, including conditional upsert with a real filter;
  - point sync;
  - payload-index and vector-name operations.
- Upsert `update_mode` is honoured off the same lookup, so `insert_only` costs nothing extra.
- `create_appendable` builds an empty appendable locally, copies it to the backend and adopts it as the write target; it also bootstraps a segmentless shard.
  - The manifest entry stays the caller's job.
  - An empty manifest opens with no write target; a missing manifest is an error.
- Payload indexes (`payload_index.rs`):
  - `create_payload_index` writes the index's `config.json` last, so readers see the index only once complete;
  - `unpublish_payload_index` drops the field from segment configs but keeps the files;
  - `delete_payload_index` removes the files, once followers have reloaded;
  - each call skips segments already done, so an interrupted call can be resumed.
- Metering: writers run unmeasured in `common::ambient`; `apply_batch_metered` reports per-point `UpdateBytes` in the outcome.

### `DeleteOnlyEdgeShard<Fs>` — `lib/edge/src/delete_only/`

Opens id trackers only (as `TrackerLookup`); its job is removing outdated copies after a rebuild.

- `open` writes nothing; writers are opened in `delete_points`, because opening an appendable writer would drop slots claimed by an in-flight batch.
- `find_outdated` returns points whose copies in the shard are all older than a given version.
- `delete_points(ids, version)`:
  - call `live_reload` first, under the shard's write lock, and decide `ids` after that reload;
  - pass a version above the cursor as of when the rebuilt segment was listed, so no follower drops a copy before it holds the rebuilt segment.

## IO backends

Beyond [uio.md], the serverless path relies on:

- `CachedBlobFile` (`lib/common/io_bridge/src/cached/`) — the append-capable object-store file.
  Reads through a local `DiskCache` mirror, appends straight to the remote.
  An append is durable once the remote acknowledges it, so the flusher is a no-op.
- `CachedFs` (`lib/common/common/src/universal_io/cached_fs/`) — snapshots one directory listing (`FileInfo`: size, mtime, etag) and serves opens from prefetched handles.
  One listing replaces N `exists` calls; `FileInfo::full_eq` detects unchanged files so a reload skips them.
- Per-store append strategies (`lib/common/io_bridge_object_store/src/append/`):
  - `NativeAppend` — write-offset append;
  - `PartCopyAppend` — multipart rewrite with server-side prefix copy;
  - `ComposeAppend` — GCS compose over the JSON API;
  - `XmlComposeAppend` — GCS compose over the XML API, for the S3 backend pointed at GCS.
- `lib/common/io_bridge_uio_grpc/` + `lib/uio-grpc-client/` — read a shard through a peer's `StorageRead` gRPC service, addressed by `(collection, shard_id, path)`.
  Server side: `src/tonic/api/storage_read_api/`.

## Tools

Under `lib/edge/tools/`; module docs carry runnable invocations.

| Package | Binary | What it does |
|---|---|---|
| `edge_tool` | `edge-tool` | `create` / `upsert` / `load-beir` / `optimize` / `upload` a local edge collection; initializes `serverless_compatible` at startup |
| `shard_query` | `edge-shard-query` | open a `ReadOnlyEdgeShard` over S3/GCS (through `DiskCache`) or a peer's gRPC, run one `scroll` / `search` / `search-sparse` / `text` / `count` / `facet` |
| `shard_update` | `edge-shard-update` | open an `UpdateOnlyEdgeShard` over a local dir or object storage, run a batch of upserts; dry-runs (`preview_batch`) by default, `--apply` writes |
| `s3_proxy` | `s3_proxy.sh` | serve a local directory as S3 with bandwidth and latency caps (Docker) |

## Testing

- Standalone integration test binaries (`<pkg>/tests/*.rs`) are banned by `tools/ast-grep/rules/standalone-integration-test-binary.yml`; integration tests live in `<pkg>/tests/integration/`.
- Feature flags are process-global and first-init-wins, so a test needing serverless flags either:
  - returns early unless `common::testing::is_process_isolated()` (nextest process-per-test), then calls `init_feature_flags` — e.g. `lib/segment/tests/integration/append_only_storages.rs`;
  - or, in a unit-test module, has every fixture initialize the same flag set, so test order does not matter — e.g. `init_serverless_feature_flags()` in `lib/edge/src/read_only/tests.rs`.
- Edge serverless unit tests need the `serverless` feature of `lib/edge`.
- Backend coverage is often expanded with `duplicate::duplicate_item` over `(MmapFile, MmapFs)` and `(IoUringFile, IoUringFs)`.
- End-to-end soak: the `model_testing` binary with `edge_verify` (feature `edge-verify` of `lib/collection`) checks `ReadOnlyEdgeShard` followers against the model; it requires the full `serverless_compatible` bundle (`lib/collection/src/model_testing/edge_verify.rs`).

## Known gaps

- Not in this repo: the out-of-process rebuilder/indexer, the serving binary; the manifest `UnderConstruction` state is unused.
- Some doc comments in `lib/edge/src/read_only/` still describe enumerator wiring that `open` no longer uses. Trust the code.
