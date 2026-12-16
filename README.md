# @anarkisti/biome-config

Shared [Biome](https://biomejs.dev) presets for Node, React, Svelte and plain web
projects. One command formats, lints and sorts imports, in Prettier's style. Biome
doesn't depend on the `typescript` package, so it never holds back a TypeScript upgrade.

## Install

```bash
yarn add -D @anarkisti/biome-config
yarn add -D -E @biomejs/biome
```

Pin Biome to an exact version, because a new release can reformat code or change a rule.

Then add a `biome.json` next to the project's `package.json`:

```jsonc
{
  "extends": ["@anarkisti/biome-config"],
  "files": { "includes": ["**", "!dist"] },
}
```

| Project           | Preset                           |
| ----------------- | -------------------------------- |
| Node, plain web   | `@anarkisti/biome-config`        |
| React             | `@anarkisti/biome-config/react`  |
| Svelte, SvelteKit | `@anarkisti/biome-config/svelte` |

And the scripts in `package.json`:

```json
"scripts": {
  "lint": "biome check .",
  "lint:fix": "biome check --write ."
}
```

## Changing a preset in a project

List the files to leave out in `files.includes`. The presets don't turn on Biome's `vcs`
option, so Biome doesn't read `.gitignore` unless the project enables it. The project's
`files.includes` replaces a preset's, while its `overrides` apply in addition to the
preset's.

## What every preset sets

- **Formatting** uses 2 spaces, double quotes, semicolons, trailing commas, 100 columns
  and LF.
- **Linting** uses Biome's recommended rules. Unused imports are errors, and unused
  variables are warnings unless their name starts with `_`.
- **Imports** are sorted. A type-only import becomes `import type`, and a mixed one keeps
  its inline `type` specifiers.

These recommended rules are off:

- `noNonNullAssertion`
- `useButtonType`
- `noAutofocus`, `noStaticElementInteractions`, `noSvgWithoutTitle`,
  `useKeyWithClickEvents`, `useMediaCaption` and `useSemanticElements`

## React

The React preset adds Biome's React rules, and a warning when a file that exports a
component exports something else too, which breaks fast refresh. Constants are allowed.

- `useExhaustiveDependencies` reports missing dependencies but not extra ones. A
  dependency that the effect never reads is usually there to run it again, and Biome's fix
  would delete it.
- The fast-refresh warning is off in `routes/` and in `*.test.tsx` and `*.spec.tsx` files.

## Svelte

The Svelte preset needs Biome 2.6.2 or later, because earlier versions report variables
used only in `class:` and `style:` shorthands as unused. Biome's Svelte support is
experimental.

- Markup, `<script>` and `<style>` are formatted as prettier-plugin-svelte does it. A line
  break moves only where there was whitespace already, so a component compiles to the same
  output.
- `src/app.html` is formatted and linted too, including its inline `<script>`.
- Biome's own Svelte rules are still in its `nursery` group, and the preset leaves them
  off. Turn them on in the project, as with `nursery.useSvelteKitResolve`.
- Biome checks less than `eslint-plugin-svelte` does. Unused props, for example, go
  unreported.
- Keep `svelte-check` for types. With TypeScript 7, run it with `--tsgo` and keep
  TypeScript 6 installed.

## Maintaining the presets

Biome doesn't apply an `extends` inside an extended config, so `react.json` and
`svelte.json` repeat `base.json`, and a test keeps them in step. The presets have no
`$schema`, because Biome would print a notice in every project on another version. They
leave `vcs` off because `vcs.useIgnoreFile` fails in a folder without a `.gitignore`.
