---
name: rust-deps
description: Add, update or audit Rust dependencies with cargo and cargo-deny. Use when adding a crate, touching Cargo.toml or Cargo.lock, or when the cargo-deny CI job fails.
---

# Rust dependencies

- Ask the user before adding a crate that the project doesn't use yet.
- A dependency is declared once, with its version and features, in
  `[workspace.dependencies]` of the root `Cargo.toml`; a crate takes it with
  `<name>.workspace = true`. `cargo add -p <crate> <name>` adds it.
- `cargo update -p <name>` updates one crate; never run a bare
  `cargo update` unless that is the request.
- Commit `Cargo.lock` with every dependency change.
- `cargo deny check` checks licenses and advisories against `deny.toml`.
  A new license is added to `deny.toml` only after the user agreed.
