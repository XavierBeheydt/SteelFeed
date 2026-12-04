---
name: web-test
description: Run the web frontend tests with Vitest. Use to verify a change under web/ or after fixing a failing web test.
---

# Web test

Run `npm test` from `web/` (Vitest, single run). While fixing, re-run only
what failed: `npm test -- <file>`. Tests never call a real server: API calls
are mocked.
