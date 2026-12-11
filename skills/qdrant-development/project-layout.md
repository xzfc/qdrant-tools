# Qdrant project layout

## Qdrant Core

- Layer 1: small/decoupled packages, in no particular order.
  - `lib/common/common`: Shared utilities (bitpacking, memory management, types, `universal_io`). Something that other projects call "utils".
  - `lib/common/dataset`, `lib/common/issues`, `lib/common/cancel`, `lib/macros`: Other utility packages.
  - `lib/common/io_bridge`, `lib/common/io_bridge_object_store`, `lib/common/io_bridge_uio_grpc`, `lib/uio-grpc-client`: UIO impls

- Layer 2: data structures (in-memory and on-disk), pretty self-contained, in no particular order.
  - `lib/wal`, `lib/posting_list`, `lib/sparse`, `lib/bm25`
  - `lib/blobstore`: Key-value storage engine, formerly `lib/gridstore`.
  - `lib/trififo`: Unused.
  - `lib/quantization`: Some parts of quantization implementation. The rest is in `lib/segment`.
  - `lib/gpu`: Vulkan wrappers for GPU-accelerated HNSW building. Entirely behind the `gpu` feature.
  - A lot of other datastructures a live in `lib/segment`, but they are more tightly coupled with the core logic.

- Layer 3: core logic, from low-level to high level.
  - `lib/segment`: Core storage and indexing. A huge package. Compiling it takes a lot of time.
    - Dense vector storage, quantized vector storage, payload storage.
    - HNSW index, various payload indexes, search.
    - Vector distance computations. (aka scorers)
  - `lib/shard`: One layer above segment. A shard orchestrates multiple segments.

- Layer 4: The Qdrant server itself, from low level to high level.
  - `lib/api`: REST and gRPC API definitions and conversions. (gRPC lives there; some REST API is there, but also in `lib/segment` and `lib/collection`).
  - `lib/collection`: One layer above shard. A collection is like a table in RDBMS.
  - `lib/storage`: One layer above collection.
  - `src`: Qdrant binary with API servers (actix-web, tonic), config parsing, and application logic.

## Qdrant Edge aka Qdrant as a library

Depends on layers 1, 2, 3, but not 4. see [./edge-lib.md].
