# spacetimedb (module bindings)

The **`spacetimedb` crate** that module AUTHORS depend on (package `spacetimedb`, lib `spacetimedb`).
Compiled INTO the user's WASM module. NOT the server core (`crates/core`, also lib `spacetimedb`) — they
never share a build graph. This crate re-exports `spacetimedb-lib`, `spacetimedb-sats`, the proc macros,
and the `bindings-sys` FFI.

## STRUCTURE
```
src/
├── lib.rs              # public API: ReducerContext, ReducerResult, re-exports. READ THE TOP COMMENT.
├── rt.rs               # runtime glue (#![deny(unsafe_op_in_unsafe_fn)])
├── table.rs            # Table / UniqueColumn / RangedIndex / PointIndex helpers used by generated code
├── http.rs             # HandlerContext for #[http] handlers
├── client_visibility_filter.rs   # Filter (feature "unstable")
├── logger.rs log_stopwatch.rs rng.rs
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| The module author's entry types | `lib.rs` — `ReducerContext`, `ReducerResult`, `Table`, `Identity`, `Timestamp` |
| Add/changed a re-export | `lib.rs` (this is where public docs live) |
| Proc macros (`#[table]`, `#[reducer]`, `#[procedure]`, `#[view]`, `#[http]`) | `crates/bindings-macro/src/` |

## CONVENTIONS
- `#![deny(unsafe_op_in_unsafe_fn)]` in `rt.rs` — wrap unsafe ops in `unsafe {}`.
- This is the **only crate strongly documented** (linked from the website). `cargo doc` runs with
  `--deny warnings` — broken intra-doc links fail CI. Write public docs HERE, using `#[doc(inline)]`.
- Features: `unstable` (client_visibility_filter), `rand`/`rand08` (RNG), `unstable`-gated APIs.
- Deprecated → do not use: `ReducerContext::identity()` / `ProcedureContext::identity()` /
  `HandlerContext::identity()` — use `.database_identity()`.

## ANTI-PATTERNS
- **`crates/bindings-macro/src/lib.rs:4`**: "DO NOT WRITE (public) DOCS IN THIS MODULE." Public docs belong
  at re-export sites in THIS crate (`crates/bindings/`), not in the macro crate.
- `Timestamp::now()` is deprecated/traps — read `ctx.timestamp`.
