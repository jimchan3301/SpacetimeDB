# spacetimedb-datastore (DEEP CORE)

Transactional storage layer. Part of the **deep core** — `docs/DEEP_DATABASE_STYLE.md` applies in full force.

## STRUCTURE
```
src/locking_tx_datastore/
├── mod.rs             # #![deny(unsafe_op_in_unsafe_fn)]
├── datastore.rs       # bootstrap() — "the most delicate function in the entire codebase"
├── mut_tx.rs tx.rs    # MutTxId / TxId — transaction handles
├── committed_state.rs # durable committed state
├── tx_state.rs        # in-progress tx state
├── state_view.rs      # read views over state
├── sequence.rs replay.rs delete_table.rs
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| Begin/commit a read-write tx | `mut_tx.rs` (`MutTxId`), `datastore.rs` |
| `bootstrap()` — NEVER change casually | `datastore.rs:99` — see DO-NOT-CHANGE comment |
| Replay logic | `replay.rs` |

## ANTI-PATTERNS (THIS CRATE)
- **`bootstrap()` (`datastore.rs:99`)**: "IMPORTANT! This is the most delicate function in the entire
  codebase. DO NOT CHANGE UNLESS YOU KNOW WHAT YOU'RE DOING!!!" It intentionally does NOT run in a
  transaction and intentionally does NOT build indexes during replay (would break replaying TX 0).
- `mut_tx.rs` (feature `unindexed_iter_by_col_range_warn`) logs warnings when iterating/filtering by an
  un-indexed column on a large table — prefer adding an index.
- Deep-core rules from `docs/DEEP_DATABASE_STYLE.md`: `assert!` not `debug_assert!`; no `usize`/`as usize`;
  no OS clock/random/IO; bounded everything. See root `AGENTS.md` for the full list.
