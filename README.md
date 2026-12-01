# @anarkisti/biome-config

Shared [Biome](https://biomejs.dev) configuration — formatter, linter and import
sorting in one tool — for Node, React, Svelte and plain web projects. Biome does not
depend on the `typescript` package, so it never holds back a TypeScript upgrade.

## Install

```bash
yarn add -D @anarkisti/biome-config @biomejs/biome
```

## Usage

`biome.json` next to the project's `package.json` (Biome resolves the preset
through it):

```jsonc
{ "extends": ["@anarkisti/biome-config"] }       // Node and plain web projects
{ "extends": ["@anarkisti/biome-config/react"] } // React
{ "extends": ["@anarkisti/biome-config/svelte"] } // Svelte and SvelteKit
```

```jsonc
// package.json
"scripts": {
  "lint": "biome check src",
  "lint:fix": "biome check --write src"
}
```

`biome check` covers formatting, linting and import order in one pass.

## What the presets set

- **Formatting** in Prettier's style: 2 spaces, double quotes, semicolons,
  trailing commas, 100 columns, LF.
- **Linting**: Biome's recommended rules, plus unused imports as errors and
  unused variables as warnings (`_`-prefixed names are ignored). Non-null
  assertions are allowed. `useButtonType` and the a11y interaction rules
  (`noStaticElementInteractions`, `useKeyWithClickEvents`, `useSemanticElements`,
  `noSvgWithoutTitle`, `noAutofocus`, `useMediaCaption`) are off for now.
- **Imports** sorted; type-only imports become `import type`, mixed ones keep
  inline `type` specifiers.
- **React** (`/react`): the React domain, and `useComponentExportOnlyModules`
  (warn, constant exports allowed) for fast refresh.
  - `useExhaustiveDependencies` reports missing dependencies but not extra ones:
    a dependency the effect never reads is usually there to re-run it, and
    Biome's fix would delete it.
  - The fast-refresh check is off in `routes/` and `*.test.tsx`/`*.spec.tsx`.
    File routes keep their components local (the router hot-reloads them), and
    tests never hot-reload.

Each preset is self-contained: Biome does not apply an `extends` inside an
extended config, so `react.json` and `svelte.json` repeat `base.json`, and a test
keeps them in sync. The presets carry no `$schema`: Biome compares it with the
running version and prints a notice in every project on another one.

The presets leave `vcs` off: `vcs.useIgnoreFile` fails outright when the config's
folder has no `.gitignore`. A project that checks its whole tree lists exclusions
in `files.includes` (`["**", "!sdks", "!build"]`).

A project's `files.includes` replaces a preset's rather than merging with it, so
exclusions live in the project. `overrides` do merge: a project's own overrides
apply alongside the preset's.

## Svelte

`/svelte` turns on Biome's full support for `.svelte` files (experimental in
Biome): markup, `<script>` and `<style>` are formatted as prettier-plugin-svelte
formats them, and linted with the base rules. It needs Biome 2.6.2 or later;
earlier versions report variables used only through `class:` and `style:`
shorthands as unused.

- Whitespace is `strict`: the formatter only moves a line break where whitespace
  already was, so components compile to the same output.
- `src/app.html` is formatted and linted too, its inline `<script>` included.
- Biome's Svelte lint rules are all in `nursery` and stay off: a rule's promotion
  out of nursery would break the preset. A project can turn one on itself, such
  as `nursery.useSvelteKitResolve`.
- Linting covers less than `eslint-plugin-svelte`'s recommended set (no
  `no-unused-props`, `prefer-writable-derived`, `require-store-reactive-access`).
  `svelte-check` still type-checks; for TypeScript 7 it runs with `--tsgo` beside
  TypeScript 6.
