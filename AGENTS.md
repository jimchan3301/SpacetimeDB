# PROJECT KNOWLEDGE BASE

**Generated:** 2026-07-15
**Commit:** 32b663242
**Branch:** release/candidate/v2.6.1-hotfix3

## OVERVIEW
SpacetimeDB is a relational database that is also a server: developers upload business
logic as a **module** (Rust/C#/TypeScript/C++) which SpacetimeDB compiles to WASM, runs
in-process, and uses to synchronize state to directly-connected clients in real time.
Single-repo monolpoly workspace: Rust core/CLI/SDKs, plus TS/C# SDKs, multi-language
modules, and a Docusaurus docs site. License: BSL 1.1.

## STRUCTURE
```
spacetimedb/
├── crates/          # Rust workspace members (server, query, storage, bindings, CLI)
│   ├── core/        #   Host runtime (v8 + wasmtime), execution, subscriptions, clientConn
│   ├── datastore/   #   DEEP CORE: locking transactions, committed/tx state
│   ├── table/       #   DEEP CORE: physical row storage (pages), bflatn, indexes
│   ├── commitlog/   #   DEEP CORE: durable WAL / history
│   ├── durability/  #   DEEP CORE: History/Durability abstraction over commitlog+snapshot
│   ├── snapshot/    #   DEEP CORE: snapshotting (local + remote)
│   ├── sats/        #   SpacetimeDB Algebraic Type System + BSATN ser/de (foundation)
│   ├── schema/      #   Schema definitions, auto-migration, cross-lang parity tests
│   ├── lib/         #   Module-facing types (Identity, ConnectionId, RawModuleDef) shared lib
│   ├── bindings/    #   `spacetimedb` crate: what module AUTHORS depend on
│   ├── bindings-macro/ #  proc macros: #[table]/#[reducer]/#[procedure]/#[view]/#[http]
│   ├── cli/         #   `spacetime` CLI binary (subcommands/)
│   ├── standalone/  #   `spacetimedb-standalone` dev server binary
│   ├── client-api/  #   HTTP/WebSocket API (axum routes) fronting databases
│   ├── engine/      #   resource + scheduling primitives
│   ├── runtime/     #   tokio runtime wrapper + deterministic simulation (sim/)
│   ├── sql-parser/  #   SQL AST + parser (vendored from sqlparser-rs)
│   ├── expr/ physical-plan/ execution/ query/  # SQL planning + execution pipeline
│   ├── sqltest/     #   sqllogictest-based SQL conformance suite + standards
│   ├── codegen/     #   Client codegen (Rust/C#/TS/C++/Unreal) from module schema
│   ├── smoketests/  #   CLI/end-to-end integration harness
│   └── testing/     #   SDK test harness + standalone integration test
├── sdks/            # Client SDKs: rust/ typescript/ csharp/ unreal/
├── modules/         # Test/example modules, kept in 4 languages for parity (Rust/C#/TS/C++)
├── templates/       # `spacetime init` project templates (per-language)
├── tools/           # Dev tooling: ci, regen, gen-bindings, clippy.sh, license-check, xtask-llm-benchmark
├── docs/            # Docusaurus docs site + STYLE.md + DEEP_DATABASE_STYLE.md
└── git-hooks/       # pre-commit runs rustfmt on staged .rs files
```

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Add a CLI command | `crates/cli/src/subcommands/` | Add file + register in `mod.rs` |
| Module proc macro | `crates/bindings-macro/src/{table,reducer,procedure,view}.rs` | |
| WASM host / syscalls | `crates/core/src/host/{v8,wasmtime,wasm_common}` | Two runtimes: v8 (default) + wasmtime |
| Execute a reducer / SQL | `crates/execution/`, `crates/core/src/host/` | |
| Transaction layer | `crates/datastore/src/locking_tx_datastore/` | `mut_tx.rs`, `tx.rs`, `committed_state.rs` |
| Row/page storage | `crates/table/src/{table,page,bflatn_*}.rs` | |
| Durability / WAL | `crates/commitlog/`, `crates/durability/` | |
| Subscriptions | `crates/core/src/subscription/` | |
| HTTP/WS API routes | `crates/client-api/src/routes/` | axum |
| Type system / BSATN | `crates/sats/src/` | `algebraic_value.rs`, `bsatn.rs` |
| Client SDK (Rust) | `sdks/rust/src/` | `db_connection.rs`, `subscription.rs`, `client_cache.rs` |
| Client codegen | `crates/codegen/src/{rust,csharp,typescript,cpp}.rs` | `spacetime generate` |
| SQL parsing→plan→exec | `sql-parser/`→`expr/`→`physical-plan/`→`execution/` | |
| Tests overview | `TESTING.md` | READ FIRST before adding tests |
| Deep-core rules | `docs/DEEP_DATABASE_STYLE.md` | READ before touching datastore/table/commitlog |
| Docs style | `docs/STYLE.md` | Vocabulary (Database vs Module) + formatting |

## CODE MAP
> Reference counts unmeasured (no LSP/codegraph index available). Grouped by role.

| Symbol/Module | Type | Location | Role |
|---------------|------|----------|------|
| `spacetimedb` | crate | `crates/bindings/` | Public crate module authors depend on |
| `ReducerContext` | struct | `crates/bindings/` | Passed to reducers; db + sender + time |
| `#[table] #[reducer]` | macros | `crates/bindings-macro/src/` | Define tables/reducers/procedures/views |
| `ModuleHost` | struct | `crates/core/src/host/module_host.rs` | Runs a database's WASM module |
| `HostController` | — | `crates/core/src/host/host_controller.rs` | Manages module lifecycles |
| `LockedTable`/`MutTx` | — | `crates/datastore/src/locking_tx_datastore/` | Transactional table access |
| `Table` | struct | `crates/table/src/table.rs` | Physical row storage |
| `History`/`Durability` | trait | `crates/durability/` | Append-only history abstraction |
| `Commitlog` | — | `crates/commitlog/src/commitlog.rs` | Durable WAL segments |
| `AlgebraicValue`/`AlgebraicType` | enum | `crates/sats/src/` | Core dynamic type system |
| `bsatn` | module | `crates/sats/src/bsatn.rs` | SpacetimeDB binary serialization |
| `DbConnection` | — | `sdks/rust/src/db_connection.rs` | Client connection + cache |
| `generate` (CLI) | cmd | `crates/cli/src/subcommands/generate.rs` | Client codegen entrypoint |

## CONVENTIONS
- **Workspace**: edition 2024, Rust **1.93.0** (`rust-toolchain.toml` — keep in sync with `rust-version`).
  Bumping the toolchain also touches Dockerfiles + `.github/workflows/benchmarks.yml`. There is NO
  Makefile/justfile — `cargo ci`/`regen`/`smoketest`/`lint`/`llm` are aliases to xtask binaries (`.cargo/config.toml`).
- **`tokio_unstable` is always on** via `.cargo/config.toml` `rustflags = ["--cfg","tokio_unstable"]`.
- **Windows build**: `x86_64-pc-windows-msvc` uses `lld-link` + `+crt-static` (massive PDB workaround).
- **rustfmt `max_width = 120`** (`.rustfmt.toml`). CI's `cargo ci lint` runs `rustfmt --check` over ALL
  tracked `.rs` files in batches of 200 (not just `cargo fmt --all`). Note: DEEP_DATABASE_STYLE's "100-col
  limit" refers to deep-core code/comment style discipline, not the formatter.
- **Versioning**: all crates share `workspace.package` version (currently 2.6.1); inter-deps pin `=2.6.1`.
  `default-members = [cli, standalone, update]` — bare `cargo build` builds these three ONLY.
- **V8 is pinned** (`v8 = "=145.0.0"`, ICU via `deno_core_icudata`); updates must also update `librusty_v8.nix`.
- **`ahash`** must keep `default-features = false` (prevents pulling `getrandom` into module dep graphs).
  `openssl` is always `vendored`. `wasmtime = "39"` with restricted default features.
- **Global allocator**: `jemalloc` (`tikv_jemallocator`) on non-MSVC, `mimalloc` on Windows MSVC, via
  `#[global_allocator]` in each binary's `main.rs` (cli, standalone). Follow this split for new binaries.
- **`crates/cli/build.rs`** embeds `templates/` + `skills/*/SKILL.md` + version metadata at build time —
  they are auto-discovered. Don't hand-edit generated `embedded_templates.rs`.

## NAMING FOOTGUNS
- **Two crates both produce a lib named `spacetimedb`**: `crates/core` (package `spacetimedb-core`, the
  **server**) and `crates/bindings` (package `spacetimedb`, the **module SDK** linked into user WASM).
  `use spacetimedb::...` means very different things depending on which crate is the dependency. They
  never coexist in one build graph (host vs `wasm32`).
- `spacetimedb-runtime` is NOT the WASM runtime — it's a thin tokio/sim-executor helper. The WASM/JS
  runtimes live in `crates/core/src/host/{wasmtime,v8}`. `spacetimedb-engine` is local DB persistence.
- Server binary `spacetimedb-standalone` has clap command name `spacetimedb`; CLI binary `spacetimedb-cli`
  has command name `spacetime`. Three names, overlapping meanings.

## ANTI-PATTERNS (THIS PROJECT)
- **No `println!`/`eprintln!`/`print!`/`eprint!`/`dbg!`** — `clippy.toml` `disallowed-macros`. Use `log::*!`/`tracing`.
  Only `cli`/`sqltest`/`bench` crates (empty `clippy.toml`) and `build.rs`/test code (`#[allow]`) are exempt.
- **`-D warnings` enforced** for clippy AND `cargo doc` (broken intra-doc links fail CI). `bindings` is the
  only crate strongly documented (linked from the website).
- **`#![forbid(unsafe_op_in_unsafe_fn)]`** in `crates/table/src/lib.rs` and `crates/primitives/src/col_list.rs`
  — cannot be overridden by `#[allow]`; wrap unsafe ops inside `unsafe fn` in their own `unsafe {}` blocks.
  `#![deny(unsafe_op_in_unsafe_fn)]` in `crates/bindings/src/rt.rs`, `crates/datastore/.../mod.rs`.
- **Deep core** (`datastore`, `table`, `commitlog`, `snapshot`, `durability`) — see `docs/DEEP_DATABASE_STYLE.md`:
  - Use `assert!`, **never `debug_assert!`** (assertions stay armed in release). ≥2 assertions/function avg.
  - **No `usize`/`isize`** in deep core — use explicit widths (`u32` row index, `u16` page offset). No `as usize`.
  - No OS clock / OS randomness / real I/O directly — these arrive as injectable inputs (DST).
  - No Tokio, no thread spawning the simulator doesn't own, no default `HashMap` (non-deterministic order).
  - Every loop has a static bound; every queue a fixed capacity; no recursion.
  - Prefer `assert!(a); assert!(b);` over `assert!(a && b)`.
  - Adding dependencies to the deep core: default answer is **no**.
- **`result_large_err` is `allow`** (workspace lint) — do not "fix" it.
- **`datastore::bootstrap()` (`datastore.rs:99`) is "the most delicate function in the entire codebase —
  DO NOT CHANGE UNLESS YOU KNOW WHAT YOU'RE DOING."** Bootstrapping intentionally does NOT take place in a
  transaction and intentionally does NOT build indexes during replay.
- **Deprecated, never use**: `Timestamp::now()` (panics on wasm — read `ctx.timestamp` instead);
  `ReducerContext/ProcedureContext/HandlerContext::identity()` → use `.database_identity()`;
  `TableSchema::from_def` → `from_module_def`; `ModuleDefBuilder`. Old btree-scan host fns → `_index_scan_range_`.
- **Module-author rules** (`skills/concepts/SKILL.md`): reducers are transactional and return NOTHING;
  reducers MUST be deterministic (no fs/net/timer/random); auto-inc IDs are NOT sequential (gaps normal);
  trust `ctx.sender` only, NEVER identity passed as args.
- **`crates/bindings-macro/src/lib.rs:4`**: "DO NOT WRITE (public) DOCS IN THIS MODULE" — write docs at
  re-export sites in `crates/bindings/` using `#[doc(inline)]`.
- **Generated files** (`tools/check-diff.sh` gate): `module_bindings/**` and `docs/llms/**` are
  `linguist-generated`; `crates/core/src/messages.rs` + `protobuf/*` are skipped by the pre-commit rustfmt.
- **pnpm release-age policy**: `minimumReleaseAge: 1440` (24h) — new npm packages must be ≥24h old. Enforced by `cargo ci lint`.
- **License**: BSL 1.1 (converts to AGPL v3 + linking exception). Subdirs with own `LICENSE` override. No per-file SPDX headers.

## UNIQUE STYLES
- **Naming** (deep core): `snake_case` fns/vars, `CamelCase` types (acronyms as words: `VsrState`), no
  abbreviations, qualifiers last in descending significance (`latency_ms_max`). 100-col limit, brace all `if` bodies.
- **Comments explain *why*, not *what***.
- **Doc vocabulary** (`docs/STYLE.md`): say "Database" (the running entity), NOT "Module", for what runs on a host.
  Clients connect to a **database**. Rows are never called "tuples". Table names are **singular**.

## COMMANDS
```bash
# Full local gate (run before pushing) — typecheck + fmt check + clippy -D warnings
tools/clippy.sh

# Build default binaries (ONLY these 3 — default-members)
cargo build                       # cli, standalone, update

# Run the dev server (single-node, binds :3000)
cargo run -p spacetimedb-standalone

# Tests — NOTE: cargo test --all EXCLUDES smoketests + sdk + bindings by design
cargo ci test                     # the orchestrated full suite (see tools/ci/src/main.rs)
cargo smoketest                   # end-to-end CLI smoketests (REBUILDS binaries first, -j16)
cargo smoketest prepare           # build binaries only (do this before raw `cargo test`)
cargo smoketest test_sql_format   # one test; or "cli::" for a filter
cargo test -p spacetimedb-sdk --test test          # SDK harness (needs a server on :3000)
cargo test -p spacetimedb-testing --test standalone_integration_test
cargo test -p spacetimedb-schema                  # includes cross-language parity tests
# SQL conformance: sqltest is a BINARY (not cargo test) — see crates/sqltest/build_standard.py

# Codegen regeneration after schema/macro changes
cargo regen
tools/check-diff.sh               # CI gate: fails if generated files aren't committed

# Lint / format
cargo lint                        # = cargo ci lint (rustfmt check + clippy -D + doc + pnpm)
cargo fmt --all
pnpm format && pnpm lint          # TS side

# Setup (once after clone)
git-hooks/install-hooks.sh        # symlink .git/hooks → git-hooks/hooks (rustfmt pre-commit)
```

## TESTING
- **Inline unit tests** are the dominant pattern: `#[cfg(test)] mod tests` at the bottom of the source
  file. `tests/` dirs are for INTEGRATION tests only. Larger suites use a co-located `tests.rs` included
  via `#[cfg(test)] mod tests;` (e.g. `crates/commitlog/src/tests/`).
- **Smoketests use PREBUILT binaries** and will silently test stale `spacetimedb-cli`/`standalone` if you
  edit them and then run `cargo nextest run`/`cargo test` directly. Always `cargo smoketest` (rebuilds) or
  `cargo smoketest prepare` first. See `crates/smoketests/DEVELOP.md`. Single combined test binary at
  `crates/smoketests/tests/integration.rs` → `tests/smoketests/mod.rs` (lists every module by hand; CI
  `check-mod-list` verifies — new test files MUST be added to `mod.rs`).
- **New smoketest** that needs optional tooling: call `require_*!()` (`require_dotnet!`, `require_pnpm!`,
  `require_emscripten!`, `require_local_server!`) at the top so it skips gracefully. Name C#-involving test
  modules so they contain `csharp` so `--skip csharp` works.
- **SDK harness** (`crates/testing/src/sdk.rs`): builds+publishes a module, runs `spacetime generate`,
  compiles the client project, runs it as a subprocess, uses exit code as pass/fail. Cross-language module
  families live in `modules/sdk-test*` (Rust/C#/TS/C++ kept in parity). Never run two harness processes at
  once — they fight over port 3000. Client reads `SPACETIME_SDK_TEST_DB_NAME` env var.
- **Cross-language parity**: `crates/schema/tests/ensure_same_schema.rs` is usually the first place schema
  drift between language modules shows up.
- **`test` feature convention**: `spacetimedb-core`/`-schema`/`-lib`/`-datastore`/`-engine`/`-commitlog`
  expose a `test` feature for shared test utils — depend with `features = ["test"]`.
- **Snapshots** = `insta` (commit `.snap`); **property** = `proptest` (commit `proptest-regressions/`);
  **compile-error UI** = `trybuild` (`tests/ui/*.rs` + `.stderr`, `tests/pass/`).
- **Benchmarks** (`crates/bench/`): every `[[bench]]` has `harness = false` (Criterion owns main).
  `cargo bench --bench special --bench generic`; CI gate is `index_scan_gate`; `cargo ci keynote-bench`.
- **Thread limits**: broad suite uses `--test-threads=2`; durability/fallocate and CI smoketests use `=1`.

## NOTES
- **`run_standalone_temp.sh`** at root is a throwaway dev helper.
- **`sdks/typescript`** is a symlink to `../crates/bindings-typescript` (the TS SDK lives under `crates/`, unlike every other language's client which lives in `sdks/`).
- **`crates/smoketests/modules/`** is a separate nested workspace, excluded from the root (`exclude = [...]`) — precompiled WASM modules reused across test runs.
- **The `bump-versions` binary is NOT in this repo** — it lives in the private `clockworklabs/SpacetimeDBPrivate` repo.
- **`tools/ci/src/main.rs`** is the orchestrator; `cargo ci` with no subcommand runs everything (`--skip <name>` to exclude). Its subcommand docs auto-regenerate into `tools/ci/README.md`.
