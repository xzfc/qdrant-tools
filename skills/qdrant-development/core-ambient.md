- Design decision: these metrics are either explicitly measured, or explicitly ignored ("unmeasured"). We don't want implicitness or any kind of "default behavior" to ever slip into the codebase; thus missing ambient scope passing would cause panic in debug builds (see `missing_scope.rs`). All 3000+ Rust tests in the codebase act as a coverage to catch missing ambient scopes; so it is unlikely that we miss any. In release builds missing scope is no-op as safety net (suboptimal; but it won't crash).
  - Thus, don't suggest to loosen these checks. If extending the functionality, make the extension to be strict and explicit, even if it means we'd have to touch all usages across the codebase. And make it debug-crash if we ever forget to touch some related place.

- For downstream edge users:
  - We'd like not to leak the concept of ambient stuff into edge API.
    Fine as internal implementation detail of Qdrant Core, but this implicit thread-local state is too confusing for public edge API users.
    All such passing should be explicit. Right now "ambientness" boundary is somewhere around edge public methods.
  - Debug panics are implementation detail of Qdrant Core.
    An "incorrect" downstream edge user code should not cause these panics (unless it's a bug in Qdrant Core).

- `reason("…")` is ugly on purpose, to keep reasoning behind unmeasured isles visible and explicit.
  Improving its ergonomics (e.g. `impl From<…>` for `Reason`) defeats the purpose.

- We have some `ambient::unmeasured`/`ambient::unmeasured_guard` that would create stray unmeasured isles for operations that we don't want to measure. This is outdated approach. The preferred approach is to let the whole root to decide whether to measure or not some random middle- or low-level operations.
  - For serverless search engine, it's a priority to use the new approach and to avoid unmeasured isles.
  - Historically, there were these use-cases for unmeasured isles:
    - "Deletes are not measured/billed for server/cloud". The new approach doesn't cover this use-case, but it's not needed now and in the near future. (we might or might not reconsider it tho)
    - "Not measured because it's not trivial to pass counters across the whole call stack". Not a problem since we migrated from explicit passing to ambient context, but some such isles remain after migration. Ok to make these measured if it's trivial.
    - "Unmeasured here because relevant operations are already measured in different part of the code (avoid double billing)". Ideally, we'd like to fix the logic so such isles no longer needed.

- For serverless search engine, all requests (cached or not) are measured and billed.
  - That means, there should not be any unmeasured isles in read-only query path.
  - Reads during open/preopen/prefetch also counts.
  - We bill based on per-collection counters.
  - Cancelled/failed queries are also billed.
  - Per-query counters are useful for diagnostic purposes (so the user can see which queries are expensive), but we don't use these for billing. Ok to let them be not 100% accurate if it's complicated to implement efficiently.
    - If a cold query triggers open, we try to attach the cost of this open to the cost of query.
