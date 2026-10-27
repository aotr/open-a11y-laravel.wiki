# Assets

The package ships the standalone open-a11y IIFE runtime in
`resources/dist/open-a11y.js`, plus the Laravel auto-init helper.

## Publish

```bash
php artisan vendor:publish --tag=open-a11y-assets
```

This copies:

```text
public/vendor/open-a11y/open-a11y.js
public/vendor/open-a11y/open-a11y-laravel.js
```

The Blade component includes both scripts once per page.

## CDN

```dotenv
OPEN_A11Y_ASSET_URL=https://cdn.example.com/open-a11y
```

The URL should point to the directory containing both files.

## Using the npm core instead

If your application already bundles the JavaScript core, install:

```bash
pnpm add @aotr/open-a11y
```

Then import the engine and adapters in your frontend entry. The Composer package
still provides Blade/Livewire markup and helpers, but the runtime is owned by your
Vite build.

## Updating the bundle

The standalone bundle is copied from the published open-a11y core. Rebuild it with:

```bash
pnpm add @aotr/open-a11y@latest
```

and copy the new `dist/open-a11y.js` into the package's `resources/dist` when
maintaining the Laravel package.

Next: [Demo](Demo)
