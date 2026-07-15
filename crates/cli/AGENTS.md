# spacetimedb-cli

The user-facing `spacetime` CLI binary (package `spacetimedb-cli`, bin `spacetimedb-cli`, clap command
name `spacetime`). A `default-members` entry — bare `cargo build` includes it. Embeds `spacetimedb-codegen`
for client bindings and bundles `templates/` + `skills/` at build time.

## STRUCTURE
```
src/
├── main.rs             # clap "spacetime" command; jemalloc(non-MSVC)/mimalloc(MSVC) allocator
├── lib.rs
├── subcommands/        # one file per command (21 of them)
│   ├── mod.rs             # command registration
│   ├── publish.rs build.rs generate.rs init.rs   # the big ones
│   ├── dev.rs start.rs server.rs                 # server lifecycle
│   ├── call.rs sql.rs repl.rs logs.rs subscribe.rs describe.rs list.rs
│   ├── login.rs logout.rs dns.rs delete.rs version.rs
│   └── project/ typescript/   # project scaffolding
└── tasks/
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| Add a new subcommand | new file in `subcommands/` + register in `subcommands/mod.rs` |
| `spacetime publish` (also sets NativeAOT-LLVM env) | `subcommands/publish.rs` (`:520` reads `native_aot`, sets `EXPERIMENTAL_WASM_AOT=1`) |
| `spacetime generate` (client codegen) | `subcommands/generate.rs` |
| `spacetime init` (`--native-aot`, `--lang`) | `subcommands/init.rs` |

## CONVENTIONS
- `crates/cli/clippy.toml` sets `disallowed-macros = []` — **this crate MAY use `println!`** (it's a CLI).
  `sqltest` and `bench` have the same exemption. Every other crate must use `log::*!`.
- `build.rs` embeds `templates/` + `skills/*/SKILL.md` + workspace version/deps + TS bindings version at
  build time. Reads `SPACETIMEDB_NIX_BUILD_GIT_COMMIT` or shells out to `git rev-parse HEAD`. New templates
  (under `templates/<name>/.template.json`) and skills are auto-discovered — do NOT hand-edit generated files.
- CLI markdown docs auto-generate; CI verifies with `cargo ci self-docs --check` / `cargo ci cli-docs`.
