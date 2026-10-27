# Testing

## Composer suite

```bash
composer test
```

Current suite: **27 tests, 146 assertions**.

It covers:

- Blade component rendering and JSON config serialization
- attribute merging and widget keys
- Livewire initial props, updates, and browser events
- Inertia React/Vue/Svelte page props and components
- service provider views, components, and publish tags
- demo routes and asset routes
- config defaults and override precedence

## Frontend checks

```bash
pnpm install
pnpm exec vp check
pnpm build
```

`vp check` runs Vite+ formatting, linting, and type checks. `pnpm build` builds
all Inertia entries.

## GitHub Actions

CI runs:

1. PHP 8.4 + Composer install
2. pnpm install, Vite+ check, and Vite+ build
3. PHPUnit through `composer test`

## Local requirements

- PHP 8.4 for the test suite (package supports PHP 8.2+)
- Node 22 + pnpm for the Inertia build
- SQLite extension for Testbench

Next: [Troubleshooting](Troubleshooting)
