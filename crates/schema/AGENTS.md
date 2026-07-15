# spacetimedb-schema

Schema definitions, type representation for codegen, and **cross-language schema parity tests**. Defines
tables/columns/indexes/reducers/views/procedures and the auto-migration machinery.

## STRUCTURE
```
src/
├── schema.rs           # TableSchema, schema extraction
├── def.rs def/         # definition structs (table/def, reducer, index...)
├── auto_migrate.rs auto_migrate/   # automatic migration planning
├── identifier.rs table_name.rs reducer_name.rs relation.rs
├── type_for_generate.rs            # types used by client codegen
├── snapshots/                      # insta snapshots for auto_migrate tests
├── error.rs
└── reserved_identifiers.txt        # reserved words list
tests/
└── ensure_same_schema.rs           # CROSS-LANGUAGE PARITY — see below
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| Add/change a schema object kind | `def.rs` / `def/` |
| Migration logic | `auto_migrate.rs` / `auto_migrate/` |
| Why schemas differ across languages | `tests/ensure_same_schema.rs` (usually the first sign of drift) |

## CONVENTIONS
- Exposes a `test` feature for downstream test crates (`features=["test"]`).
- **`tests/ensure_same_schema.rs`** compares extracted schemas of equivalent modules across languages
  (`benchmarks`, `module-test`, `sdk-test`, `sdk-test-connect-disconnect` families). If you add/update a
  cross-language module family, consider covering it here. C#-involving tests are wrapped in a module named
  `...csharp` so `--skip csharp` works when dotnet is absent.

## ANTI-PATTERNS
- `TableSchema::from_def` (`schema.rs:1474`) is deprecated → use `TableSchema::from_module_def`.
- Snapshots are committed under `src/snapshots/` (inline tests) — keep them updated (insta).
