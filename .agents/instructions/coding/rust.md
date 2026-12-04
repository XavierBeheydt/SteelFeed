# Rust coding rules

Applies to every Rust file in the repo.

- One Cargo workspace, edition 2024; the toolchain is the one pinned in
  `rust-toolchain.toml`. Package metadata, dependencies and lints are
  declared once in the root `Cargo.toml` (`[workspace.package]`,
  `[workspace.dependencies]`, `[workspace.lints]`) and inherited by each
  crate.
- The layout is the one `cargo fmt` produces with rustfmt's defaults: four
  spaces, lines up to 100 characters.
- Clippy runs with `clippy::pedantic` as warnings, and warnings fail CI.
- No `unsafe`.
- No `unwrap()`, `expect()` or `panic!` outside tests, except where a failure
  is a bug of the program; then `expect` says why it cannot fail.
- `steelfeed-core` returns its own error type; the binary maps it to an HTTP
  status or an MCP error at the edge.
- `steelfeed-core` knows nothing of HTTP routes, the CLI or MCP: those live
  in the binary crate.
- Nothing blocks the async runtime: no blocking I/O or long computation in
  an `async fn` without `spawn_blocking`.
- SQL lives in `steelfeed-core` only, always with bound parameters, never
  built by formatting values into the query.
- Doc comments (`///`) are added on need, not by default: for a public item
  whose use the name and the signature don't tell.
