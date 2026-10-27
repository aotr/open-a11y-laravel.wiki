# open-a11y Laravel

**Blade, Livewire, and Inertia surfaces for the open-a11y accessibility widget.**

open-a11y Laravel is the native Laravel package for the open-a11y runtime. It
ships a Blade component, a Livewire component, publishable config and assets, a
standalone browser bundle, and complete Inertia React, Vue, and Svelte examples.

![open-a11y Laravel surfaces](https://raw.githubusercontent.com/aotr/open-a11y-laravel/main/art/overview.png)

## Surfaces

| Surface | Page |
| --- | --- |
| Blade component | [Blade](Blade) |
| Livewire component | [Livewire](Livewire) |
| Inertia + React | [Inertia React](Inertia-React) |
| Inertia + Vue | [Inertia Vue](Inertia-Vue) |
| Inertia + Svelte | [Inertia Svelte](Inertia-Svelte) |

## Install

```bash
composer require aotr/open-a11y-laravel
```

Publish the browser assets:

```bash
php artisan vendor:publish --tag=open-a11y-assets
```

The package is auto-discovered by Laravel. The Blade and Livewire components load
the published bundle once per page.

## Requirements

- PHP 8.2+
- Laravel 12
- Livewire 3 for the Livewire component
- Inertia 3 + React 19, Vue 3, or Svelte 5 for the Inertia examples
- Node + pnpm only when rebuilding the Inertia demo assets

## Demo

The Testbench workbench includes all five surfaces:

```bash
composer install
pnpm install
composer demo
```

Open **http://127.0.0.1:4179** and use the navigation.

| Route | Surface |
| --- | --- |
| `/blade` | Blade |
| `/livewire` | Livewire |
| `/inertia-react` | Inertia React |
| `/inertia-vue` | Inertia Vue |
| `/inertia-svelte` | Inertia Svelte |

## Repository

- Source: https://github.com/aotr/open-a11y-laravel
- Packagist: https://packagist.org/packages/aotr/open-a11y-laravel
- JavaScript core: https://github.com/aotr/open-a11y/wiki
- MIT licensed
