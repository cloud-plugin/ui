# Spitzli UI

Browser UI components, design tokens, the isolated plugin document builder and bridge for Spitzli Cloud. The [release-checklist](https://github.com/cloud-plugin/release-checklist) repository demonstrates a UI-only plugin.

Run `bun test` to validate the builder and document.

Source changes start in [Spitzli Cloud Core](https://github.com/spitzli/cloud) (packages/ui). This repository provides independently consumable release snapshots.

## 0.2 migration

Import Svelte 5 components from `@spitzli/ui` and the design sheet from
`@spitzli/ui/design.css`. Browser plugins that used DOM helpers at the package
root must now import them from `@spitzli/ui/plugin`. The bridge speaks protocol
1. The build entry remains `@spitzli/ui/build`. This Git snapshot follows
the Core package exports. Only the Core workflow publishes to npm.
