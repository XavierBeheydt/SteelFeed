# SteelFeed

A minimal, self-hosted feed reader in Rust: feeds organized in nested folders
and tagged, a light web UI installable as a PWA, and an MCP server so an AI
can read the feeds. Single user, shipped as one container.

## Status

Nothing to run yet. Work is tracked in
[issues](https://github.com/XavierBeheydt/SteelFeed/issues), grouped by
milestone.

## Stack

Rust (tokio, axum, sqlx + SQLite, rmcp) · Svelte 5 + TypeScript + Vite ·
Podman or Docker

## Contributing

Issues and pull requests are welcome. Pull requests target the `dev` branch.
Agents and humans follow [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
