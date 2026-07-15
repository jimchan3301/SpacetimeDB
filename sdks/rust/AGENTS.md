# spacetimedb-sdk (Rust client SDK)

The Rust **client** SDK (package `spacetimedb-sdk`). Connects to a running SpacetimeDB database over
WebSocket, maintains a local cache of subscribed tables, and dispatches reducer calls. Has a `browser`
feature for in-browser (wasm32) clients. NOT a module-author crate (that's `crates/bindings`).

## STRUCTURE
```
src/
├── lib.rs              # public API: DbConnectionBuilder, DbContext, Event, Table
├── db_connection.rs    # WsConnection + the WebSocket/parse loop (advance_one_message)
├── db_context.rs       # DbContextImpl — reducer dispatch
├── client_cache.rs     # local mirror of subscribed tables
├── subscription.rs     # subscription lifecycle
├── websocket.rs        # transport
├── event.rs callbacks.rs  # event/callback model
├── credentials.rs compression.rs error.rs metrics.rs table.rs spacetime_module.rs
tests/
├── test.rs             # SDK harness driver — declares the cross-language suites via macros
├── test-client/ connect_disconnect_client/ procedure-client/ view-client/ ...   # subprocess client bins
└── test-counter/       # TestCounter: semaphore-with-timeout for async event assertions
```

## WHERE TO LOOK
| Task | Location |
|------|----------|
| Open a connection | `db_connection.rs` `DbConnectionBuilder`, `lib.rs` |
| The message loop | `db_connection.rs` `advance_one_message` / `WsConnection` |
| Add an SDK test case | `tests/test.rs` (`declare_tests_with_suffix!`, `procedure_tests!`, `view_tests!`) |
| Async event assertions | `tests/test-counter` (`TestCounter` — semaphore + timeout) |

## CONVENTIONS
- **`browser` feature** builds the same SDK for `wasm32-unknown-unknown` (in-browser Rust clients). CI runs
  a separate clippy pass with `--features browser`.
- Test harness: see root `AGENTS.md` TESTING section + `TESTING.md`. Client projects run as subprocesses;
  pass/fail = exit code. `SPACETIME_SDK_TEST_DB_NAME` env var carries the DB name; server at `http://localhost:3000`.
- Adding a new client language: create `modules/sdk-test-XX` + `modules/sdk-test-connect-disconnect-XX`, add
  `declare_tests_with_suffix!(xxlang, "-XX")` to `tests/test.rs`, keep schema identical (verified by
  `crates/schema/tests/ensure_same_schema.rs`).
