# Conventions for Qdrant development

## Contents

- Fix the thing, not around it
- Changing existing code
- Compile error over silent default
- Style
- Comments
- Performance

## Fix the thing, not around it

When the code in front of you does not fit what you need, change it and its callers.
Read the callers and the commit that shaped it first: what they need decides the new shape.
The number of call sites is not a reason to keep a shape.
"Not worth the churn", "avoids touching the callers", "smallest diff" are the excuse, not the design.

Example: `score` takes a lazy iterator, and your change needs to walk the ids twice.
```rust
// Rejected: the signature still promises laziness, the body breaks the promise.
fn score(ids: impl Iterator<Item = Id>) { let ids = ids.collect::<Vec<_>>(); … }

// Callers stream millions of ids, so laziness still matters: restructure to one pass.
fn score(ids: impl Iterator<Item = Id>) { for id in ids { … } }

// Every caller already holds a slice, so laziness matters no more: drop the generic, fix the callers.
fn score(ids: &[Id]) { … }
```

A rewrite keeps what the old code was built for: batching, laziness, dedup, parallelism.
Lost by accident before: `check(id)` in a loop inside a batched path; a dedup dropped while fixing a quota; a thread pool replaced by a single-threaded executor.
What lost its last user goes away together with everything that only served it: the parameter, the helper, the `#[allow]`.

Triggers: reaching for one of these to make code compile or pass means you are at the rejected variant.
- `clone`, `collect`, `to_owned`, `to_vec`: materializes or copies what was lazy or borrowed.
- `Arc`, `Box`, `dyn`, `Mutex`, `'static`: adds indirection or shared ownership where types were concrete and scoped.
- `P::CONST` passed down as an argument, a `bool` made from a type parameter: turns a compile-time choice into a runtime one.
- `.ok()`, `Default`, `Option`, `unwrap_or_default`: makes a required value or an error optional.
- `Any`, `unsafe`, `unwrap_unchecked`, a lint suppression: switches a check off.
- A conversion helper, `map_err` at every call site, a re-export, a wrapper type: adapts between two shapes that should be one.
- A thin wrapper kept for old callers, an `impl Into`/`impl Borrow` parameter, a dummy value built to satisfy a signature: avoids updating the call sites.

## Changing existing code

- If adding new abstraction/helper, make sure it is warranted.
  Maybe you can fix existing code instead (and update all callers), so the new abstraction is not necessary?
  Search for an existing facility before writing one: the codebase's helpers, the library's built-in, a well-known maintained dependency.
  Structured formats are parsed by their parser.

- No "semver compatibility" or "backward compatibility shims", no re-exports from the old location.
  When code changes or moves into a different module, update all the callsites and imports across the code base.

- Benchmarks and tests are not precedent for production code. Don't justify a pattern in `lib/*/src/**` by pointing at `benches/`, `tests/`, or items under `#[cfg(test)]`/`#[cfg(feature = "testing")]`.

- Fix a bug once, where it originates, at the boundary every case passes through, not just the reported/perceived case.
  A second special case for the same cause means the first fix was at the wrong level.

- Never reach green by adjusting the check: no tuned sleeps, raised timeouts or budgets, loosened or hand-edited assertions, disabled tests, or suppressed output.
  A metric that improved because the work stopped happening did not improve.

- When refactoring tests, investigate and edit each affected test separately.
  Anti-pattern: mass-edit tests in an automated way.

## Compile error over silent default

Code in tests and benchmarks is exempt from this section.

- Prefer a compile error to a silent default.
  Parameters and fields are mandatory: no "omitted means X", no optional field that switches a mode, no `Default` to satisfy a lint.

- Don't fill structs with `..Default::default()`. Set every field so new fields don't get defaults silently.

- If a conversion can fail, implement `TryFrom`, not a `From` that falls back to a default.

- Use enums instead of `bool` parameters.

- Mark results that must not be ignored with `#[must_use]`.

- Explicit exhaustive matches over catch-all `_` arm, so we don't miss handling new enum variants when they are added later.
  ```rust
  // bad: a new `MyEnum::Quux` is silently ignored.
  match my_enum {
      MyEnum::Foo(x) => handle(x),
      _ => (),
  }

  // good: adding `Quux` is a compile error here.
  match my_enum {
      MyEnum::Foo(x) => handle(x),
      MyEnum::Bar(..) | MyEnum::Baz(..) => (),
  }

  // often bad: the same catch-all under syntax sugar.
  if let MyEnum::Foo(x) = my_enum { … }
  matches!(my_enum, MyEnum::Foo(..))
  ```
  Exception: it's OK if you are sure that newly added enum variants will not affect the logic.

- Similarly, prefer explicit field ignoring using `: _` over using `..`.
  ```rust
  // bad
  let MyStruct { a, b, .. } = my_struct;

  // good
  let MyStruct { a, b, c: _, d: _ } = my_struct;

  // OK: newly added fields will not affect the logic.
  let status_code = match &my_error {
      MyError::BadInput { .. } => StatusCode::BAD_REQUEST,
      MyError::NotFound { .. } => StatusCode::NOT_FOUND,
  };
  ```

- Don't collapse an IO error into "absent"/`None`. Propagate error up the stack even if it would require changing the signatures or traits across the whole code base. Anti-pattern to look: `.ok()`.
  Exception: if proper error propagation is non-trivial or might impact the performance of hot loops, leave short note, e.g. `// TODO(uio): propagate errors`.

## Style

- New dependencies go to `workspace.dependencies` in the top-level `Cargo.toml` first, then to the specific package's `Cargo.toml`.
- Use `fs_err` as drop-in replacement for `std::fs` that differs only in `use` statements.
  ```rust
  // bad
  let f = fs_err::File::open(…)?;
  fs_err::create_dir_all(…)?;

  // good: feels like `std::fs`
  use fs_err as fs;
  use fs_err::File;
  let f = File::open(…)?;
  fs::create_dir_all(…)?;
  ```
- When using types, add them to imports: `-> OperationResult<bool>`, not `-> crate::common::operation_error::OperationResult<bool>`.
- `size_of` and `align_of` are already in the prelude: just `size_of::<X>()`, no `use std::mem::size_of;`, no `std::mem::size_of::<X>()`.
- Explicit `SomeType::from(x)` over implicit `x.into()`.
- `#[expect(…)]` over `#[allow(…)]`; `cfg_attr` it if the warning is conditional.
- In new code, don't use the `transmute_*` helpers (`transmute_from_u8`, `transmute_to_u8_slice`, …).
  Use `bytemuck` or `zerocopy` crates instead.
- Don't co-locate structures in large files, prefer isolating logical blocks in independent files / modules.

## Comments

- The default number of new comments is zero.
  When code needs a comment to be understood, rename or restructure first; when an invariant needs one, try a type or a test first.
- The doc comment does not inventory the function's behavior; the source code and types do.
  Litmus test: if editing the function code forces a doc comment edit (especially if it's yet another paragraph slapped onto the doc), the doc is too detailed.
  Remove insignificant details instead of adding more, so the next code change leaves the doc alone; otherwise the doc grows into "comment cancer".
  Brief non-local notes are OK: why the item exists or how the rest of the code relies on it (the exact callers are the IDE's "find usages" job).
- Don't add comments that describe the process of changing code or compare its versions: no past tense verbs like added, removed, or changed; no "this code now handles".
  Bad: `this.timeout(10_000); // Increase timeout for API calls`.
  A reader doesn't know what the timeout was increased from, and doesn't care about the old behavior.
- No intra-link `[]()` noise. Use `[]`.
  ```rust
  /// bad: [`UniversalRead::reopen`](crate::universal_io::UniversalRead::reopen)
  /// good: [`crate::universal_io::UniversalRead::reopen`]
  ```

## Performance

Avoid allocations where possible.
In hot loops (e.g. HNSW), also avoid adding new branching and new `dyn` dispatch.
A segment can contain up to 4 billion points. We can't afford storing such big collections in memory.

Performance anti-patterns:

- Anti-pattern: using `.collect()` on iterators.
  Especially, multiple collections in the same pipeline, e.g. `.collect().into_iter().….collect()`.
  Instead, prefer lazy iteration and collect only when necessary.

- Anti-pattern: using `.collect()` to convert `Iterator<Item = Result<T>>` into `Result<impl Iterator<Item = T>>`.
  ```rust
  // bad: `.collect()` allocates memory
  it.collect::<OperationResult<Vec<_>>>()?.into_iter().map(…).filter(…)

  // good: `.process_results` from itertools doesn't allocate memory
  it.process_results(|it| it.map(…).filter(…))?
  ```

- Anti-pattern: "catching" errors in iterators by capturing `Option<E>` from inside the closure.
  `.process_results` is always better than juggling with errors.
  ```rust
  // bad
  let mut first_err = None;
  foo(it.filter(|x| match condition(x) {
      Ok(keep) => keep,
      Err(err) => {
          first_err.get_or_insert(err);
          false
      }
  }));
  if let Some(err) = first_err { return Err(err); }

  // good: `try_filter` is from `common::iterator_ext::IteratorExt`
  it.try_filter(|x| condition(x)).process_results(|it| foo(it))?
  ```

- Anti-pattern: converting generic or ZST parameters to runtime parameters.
  ```rust
  // bad: defeats the purpose of `P` being a compile-time parameter (monomorphization).
  fn foo<P: AccessPattern>(…) { bar(P::IS_SEQUENTIAL, …) }

  // good: pass `P` as a generic parameter.
  fn foo<P: AccessPattern>(…) { bar::<P>(…) }

  // good: practically the same as above when `p` is ZST.
  fn foo(p: impl AccessPattern, …) { bar(p, …) }
  ```
