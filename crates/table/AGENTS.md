# spacetimedb-table (DEEP CORE)

Physical row storage: pages, fixed+var-length layout, BSATN validation, indexes. Part of the **deep core**
— `docs/DEEP_DATABASE_STYLE.md` applies in full force.

## STRUCTURE
```
src/
├── table.rs            # Table — the physical row container
├── page.rs pages.rs page_pool.rs   # 64KiB page allocation pool
├── bflatn_from.rs bflatn_to.rs     # BSATN ↔ row encode/decode
├── static_layout.rs static_bsatn_validator.rs row_type_visitor.rs
├── var_len.rs          # VarLenMembers unsafe trait — var-length object storage
├── indexes.rs table_index/         # point + ranged indexes
├── eq.rs eq_to_pv.rs row_hash.rs pointer_map.rs read_column.rs fixed_bit_set.rs
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| Insert/read/delete rows | `table.rs` |
| How a row is laid out in a page | `static_layout.rs`, `bflatn_from.rs`/`bflatn_to.rs` |
| Var-length data (strings/blobs) | `var_len.rs` — read the SAFETY contract first |
| Indexes | `indexes.rs`, `table_index/` |

## ANTI-PATTERNS (THIS CRATE)
- `#![forbid(unsafe_op_in_unsafe_fn)]` at `src/lib.rs:1` — **cannot** be `#[allow]`'d locally. Every unsafe
  op inside an `unsafe fn` MUST be wrapped in its own `unsafe {}` block.
- `unsafe trait VarLenMembers` (`var_len.rs:~320`) + `visit_var_len[_mut]` carry strict obligations:
  `row` must be properly aligned and exactly the row's byte length; the two visit fns MUST visit the same
  set of `VarLenRef`s in the same order (Page and friends depend on this). Var-len objects never store
  padding; a granule never holds > `VarLenGranule::DATA_SIZE` (62) bytes; granules are never len-0.
- Deep-core rules apply (`assert!` not `debug_assert!`; explicit integer widths; no `usize`). See root `AGENTS.md`.
