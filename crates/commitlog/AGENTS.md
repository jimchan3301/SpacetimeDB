# spacetimedb-commitlog (DEEP CORE)

Durable write-ahead log / history. Append-only segments of transactions for durability + replication.
Part of the **deep core** — `docs/DEEP_DATABASE_STYLE.md` applies in full force.

## STRUCTURE
```
src/
├── commitlog.rs        # Commitlog — segment manager
├── commit.rs segment.rs        # commit + segment format
├── payload.rs payload/         # transaction payload encoding
├── index/ stream/ stream.rs repo/   # index, streaming, repository helpers
├── varint.rs varchar.rs        # length-prefixed encoding
├── tests.rs tests/             # bitflip/partial/helpers (proptest regressions committed)
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| Append/read transactions | `commitlog.rs`, `commit.rs` |
| Corruption / bitflip testing | `tests/bitflip.rs` (proptest) |
| Segment format | `segment.rs` |

## ANTI-PATTERNS / CONTRACT
- Bundling multiple transactions into one commit is risky: "a torn write will corrupt ALL transactions
  contained in a commit" — "very unclear when it is both correct and beneficial to bundle more than a
  single transaction into a commit." See `crates/durability/src/lib.rs` for the `Durability` trait contract.
- Deep-core rules apply (`assert!` not `debug_assert!`; explicit integer widths; no `usize`). See root `AGENTS.md`.
- Proptest regression files are committed under `proptest-regressions/` — do not delete.
