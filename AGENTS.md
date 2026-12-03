# AGENTS.md

Small Rust project: a single-threaded HTTP server built only on `std` (no crates). `src/main.rs` is the whole program; `src/index.html` is the only served page.

## Commands

- `cargo run` — build and serve on `http://127.0.0.1:7878` (port is hardcoded).
- `cargo build`, `cargo clippy`, `cargo fmt` — the available verification steps.
- There are no tests, test harness, CI, or linters configured beyond the above.

## Gotchas

- `index.html` is embedded at compile time via `include_str!` in `src/main.rs`. Editing the HTML requires a rebuild/restart; changes are not picked up by a running server.
- Only the exact request line `GET / HTTP/1.1` gets a `200 OK`. Every other path/method falls into the empty `else` branch and the connection is dropped without a response.
- Requests are handled sequentially on the main thread, and there is no keep-alive or error handling beyond `unwrap()`.
- `Cargo.lock` has no dependencies — keep changes std-only unless adding a crate is intentional. Edition is 2024 (needs a recent toolchain).
- The release profile is size-tuned (`lto`, `strip`, `panic = "abort"`); `panic = "abort"` means no unwinding in release builds.
