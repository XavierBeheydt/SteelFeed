---
name: rust-format
description: Format Rust code with rustfmt. Use after editing Rust files, before committing, or when asked to format code or fix formatting.
---

# Rust format

Run `cargo fmt --all` from the repository root; `cargo fmt --all --check`
only reports. The layout is rustfmt's default with the edition of the
workspace; don't pass style flags or add a `rustfmt.toml` to make code pass.
