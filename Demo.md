# Demo

The repository includes a Testbench workbench with all five surfaces.

## Run

```bash
composer install
pnpm install
composer demo
```

`composer demo` runs the Vite+ build and starts the Testbench server on
http://127.0.0.1:4179.

## Routes

| Route | Surface |
| --- | --- |
| `/blade` | Blade component |
| `/livewire` | Livewire component |
| `/inertia-react` | Inertia React 19 |
| `/inertia-vue` | Inertia Vue 3 |
| `/inertia-svelte` | Inertia Svelte 5 |

Each page includes a live customizer, current engine state, and the same shared
accessibility runtime.

## Art

The repository README uses the art in `art/`:

- `overview.png`
- `inertia-react.png`
- `inertia-vue.png`
- `inertia-svelte.png`

## Inertia assets

The demo builds Inertia entries with Vite+ and Laravel Vite into the Testbench
public directory. Production applications should add the entries to their own
`vite.config.ts` and include `@vite(...)` in the Inertia root view.

Next: [Testing](Testing)
