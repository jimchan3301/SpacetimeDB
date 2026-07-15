# spacetimedb-sats

SpacetimeDB Algebraic Type System (sats) + BSATN binary serialization. The foundational type layer used by
the server, the module SDK, and client SDKs. Stands for "SpacetimeDB Algebraic Type System."

## STRUCTURE
```
src/
├── algebraic_type.rs algebraic_value.rs algebraic_value_hash.rs   # core dynamic types
├── product_type.rs product_value.rs product_type_element.rs       # product (struct/tuple) types
├── sum_type.rs sum_value.rs sum_type_variant.rs                   # sum (enum) types
├── array_type.rs array_value.rs
├── bsatn.rs            # SpacetimeDB binary serialization entrypoint
├── de.rs ser.rs        # Deserialize / Serialize traits + impls
├── typespace.rs resolve_refs.rs layout.rs   # type resolution + memory layout
├── hash.rs hex.rs buffer.rs size_of.rs satn.rs   # hashing, hex, sizing, satn (text) format
├── timestamp.rs time_duration.rs uuid.rs primitives.rs meta_type.rs
├── convert.rs proptest.rs raw_identifier.rs memory_usage_impls.rs
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| Define a new built-in type/value | `algebraic_type.rs`, `algebraic_value.rs` |
| (De)serialize a value to bytes | `bsatn.rs`, `de.rs`, `ser.rs` |
| Type resolution across a typespace | `typespace.rs`, `resolve_refs.rs` |

## ANTI-PATTERNS
- **`Timestamp::now()` (`timestamp.rs:25`) is `#[deprecated]` AND traps** — it calls `unimplemented!()` on
  `wasm32-unknown-unknown`. Modules must read `ctx.timestamp` from `ReducerContext` instead. Never use it.
