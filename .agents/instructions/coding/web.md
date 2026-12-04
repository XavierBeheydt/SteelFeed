# Web coding rules

Applies to every file under `web/` (Svelte, TypeScript, CSS, HTML).

- Svelte 5 with runes (`$state`, `$derived`, `$props`, `$effect`); no legacy
  stores or `export let`.
- TypeScript in strict mode, in components too (`<script lang="ts">`); no
  `any`.
- The layout is the one Prettier produces with the config of `web/`: two
  spaces, lines up to 80 characters.
- The design is handmade: no UI kit and no CSS framework. Colours, spacing
  and type sizes are CSS custom properties, defined once; a component's
  styles stay in its `<style>` block.
- Every call to the server goes through the one API client module; a
  component never calls `fetch` itself.
- Layouts work on a phone and on a desktop.
