---
name: web-lint
description: Lint and type-check the web frontend with ESLint and svelte-check. Use before committing changes under web/.
---

# Web lint

Run from `web/`:

```sh
npm run lint
npm run check
```

`lint` runs ESLint, `check` runs `svelte-check` (types included). The rules
come from the configs of `web/`; don't disable a rule to make code pass.
