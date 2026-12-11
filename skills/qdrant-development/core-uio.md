# `universal_io`

Universal I/O aka universal_io aka UIO.

A storage-backend abstraction in `lib/common/common/src/universal_io/`.

- `lib/common/common/src/universal_io/traits/` - the interface available to callers.

Implementations:
- mmap: `MmapFile`.
- io_uring: `IoUringFile`.
- AWS/GCS/S3/Azure: `BlobFile<A>`. `A` is concrete impl.
- Disk Cache: `DiskCache<S>`. Wraps other impls, e.g. `DiskCache<BlobFile<…>>`, copies the data to local mmaps.

Right now, most on-disk data structures hardcoded to use `MmapFile`. But don't assume that these will be always `MmapFile`-only, assume they will support all of them (we'll migrate eventually).

Performance considerations. All scenarios fall into two buckets:
1. In-RAM mmap, i.e. MmapFile when the data fits into the RAM/disk cache.
   Every allocation or branch hampers the performance. So, abstractions must be zero-cost.
2. Everything else:
   - mmap, when the data doesn't fit into the disk cache.
   - io_uring
   - S3
   Disk/network access time is much larger than branching/allocations, thus we can afford an allocation or few branches per request.

The in-RAM mmap is the reason of the following design choices:
- That's why `AccessPattern` is a generic parameter, not a runtime boolean. (avoid branching in hot loops)
- That's why reads return a `Cow`, not a `Vec`. Mmap returns the borrowed variant, and we hope that the compiler unroll these into a plain slice without `Cow`.
Don't undermine/pessimize these choices for in-RAM mmap scenario. E.g., converting `AccessPattern` to a runtime boolean is an anti-pattern.

Similarly, S3 is the reason of these design choices:
- batched reads (`read_batch`, `read_iter`, etc), because sequential calls to `.read()` are cost-prohibitive.
- `read_whole` (read whole file without separate `.len()` request).
Don't undermine/pessimize these either. So batched lookups should be treated as the *primary* read path when writing or reviewing index code, even though they give little benefit on today's mmap-only deployments.

When considering performance, take into account all of the above points. Usage sites should assume that any implementation could be used.

## Code conventions

- When implementing batched methods, read "batched" as "streaming". I.e. don't split the input iterator into chunks of N elements.

- `U: UserData` will lets you pass arbitrary values. Numbers, vectors, mutable references, structures, whatever. Don't downgrade it to slice index.
  ```rust
  // bad
  something.read_batch(
      keys.iter().enumerate(),
      Random,
      |idx /*: usize*/, data| {
          // bad: index (`[]`) accessing. Often implies that the `values` vector need to be prepared in advance.
          f(data, &mut values[idx]);
      }
  )?;
  
  // good
  something.read_batch(
      std::iter::zip(&mut values, &keys), // good: need to pass mutable reference — then pass mutable reference, not its index.
      Random,
      |key /*: &mut Key*/, data| {
          f(data, key);
      }
  )
  ```
