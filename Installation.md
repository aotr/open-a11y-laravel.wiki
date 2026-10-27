# Installation

## Composer

```bash
composer require aotr/open-a11y-laravel
```

Laravel package discovery registers:

```text
Aotr\OpenA11y\OpenA11yServiceProvider
```

## Publish assets

```bash
php artisan vendor:publish --tag=open-a11y-assets
```

This copies the runtime to `public/vendor/open-a11y/`.

## Optional config and views

```bash
php artisan vendor:publish --tag=open-a11y-config
php artisan vendor:publish --tag=open-a11y-views
```

## Blade

```blade
<x-open-a11y::widget
    :config="[
        'position' => 'bottom-right',
        'brand' => ['primary' => '#0f6b4f'],
    ]"
/>
```

## Livewire

```blade
<livewire:open-a11y::widget position="bottom-right" :blur="true" />
```

## Inertia

Install the frontend adapter you use:

```bash
pnpm add @aotr/open-a11y @inertiajs/react react react-dom
pnpm add @aotr/open-a11y @inertiajs/vue3 vue
pnpm add @aotr/open-a11y @inertiajs/svelte svelte
```

See the matching Inertia page for the entry setup.

## Requirements

- PHP 8.2+
- Laravel 12
- Livewire 3
- Inertia 3 and a supported frontend adapter for Inertia examples
- Node/pnpm only for the demo or rebuilding published assets

Next: [Blade](Blade) · [Livewire](Livewire)
