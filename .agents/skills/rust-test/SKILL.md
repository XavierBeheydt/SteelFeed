---
name: rust-test
description: Run the Rust tests with cargo test, or add new ones. Use to verify a Rust change, after fixing a failing test, or when asked to write tests.
---

# Rust test

Run `cargo test --workspace --locked` from the repository root. While fixing,
re-run only what failed: `cargo test -p <crate> <test-name>`.

- Unit tests live in a `#[cfg(test)] mod tests` at the end of the file they
  test; tests of a crate's public API live in `crates/<crate>/tests/`.
- Tests never hit the network: feeds come from the fixtures in
  `crates/steelfeed-core/tests/fixtures/`, served by the local test server.
- A test that needs a database opens an in-memory SQLite one and runs the
  migrations.
