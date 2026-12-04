# Repository layout

Where things live. Read this before creating a file or a directory; if
nothing fits, ask instead of adding a top-level directory.

| Path                                   | Content                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------ |
| `crates/steelfeed-core/`               | The library: domain model, storage, fetching, parsing, OPML, scheduler   |
| `crates/steelfeed-core/migrations/`    | SQLite migrations, embedded in the library                               |
| `crates/steelfeed-core/tests/`         | Tests of the library's public API                                        |
| `crates/steelfeed-core/tests/fixtures/` | Feeds and pages served by the local test server                          |
| `crates/steelfeed/`                    | The binary: CLI, HTTP API, MCP server, embedded web assets               |
| `web/`                                 | The SPA (Svelte 5, TypeScript, Vite); `web/dist/` is ignored by git      |
| `docs/`                                | Documentation (Markdown): deployment, MCP tools                          |
| `.github/workflows/`                   | CI (`ci.yml`)                                                            |
| `.agents/instructions/`                | Agent instructions                                                       |
| `.agents/instructions/coding/`         | Coding rules, one file per language                                      |
| `.agents/skills/`                      | Skills, one directory per skill                                          |
| `.claude/skills`                       | Link to `.agents/skills`, so Claude Code finds the same skills           |
| `.worktrees/`                          | Git worktrees, ignored by git (see [repo-workflow.md](repo-workflow.md)) |
| `target/`                              | Cargo build directory, ignored by git                                    |

Root files: `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, `deny.toml`,
`Containerfile`, `.containerignore`, `compose.yaml`, `.env.example`,
`.editorconfig`, `.gitattributes`, `.gitignore`, `AGENTS.md`, `LICENSE`,
`README.md`.

## Rules

- Build outputs and generated files never go in the tree: they live in
  `target/` and `web/dist/`, ignored by git.
- A path, a host or a port is never hardcoded: it is read from the
  configuration (environment, `.env`), and `.env.example` lists every
  variable.
- A new directory or a new kind of file updates this page in the same
  change.
