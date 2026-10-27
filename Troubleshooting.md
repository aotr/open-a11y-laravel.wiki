# Troubleshooting

## Component not found

Run:

```bash
composer dump-autoload
php artisan package:discover
```

Confirm `Aotr\OpenA11y\OpenA11yServiceProvider` is discovered.

## Runtime 404

Publish assets:

```bash
php artisan vendor:publish --tag=open-a11y-assets
```

Confirm `public/vendor/open-a11y/open-a11y.js` exists and
`OPEN_A11Y_ASSET_URL` points at the right directory.

## Livewire component not registered

- Confirm Livewire 3 is installed.
- Clear caches:

```bash
php artisan optimize:clear
```

## Inertia page blank

- Check the browser console for a Vite manifest error.
- Run `pnpm build` (or `pnpm dev`).
- Confirm `@vite(...)` points at the correct entry.
- Confirm the Inertia root view includes `@inertia` and `@inertiaHead`.
- In production, confirm the manifest is in the application's public build path.

## Inertia SSR errors

The demo disables SSR. If you enable SSR, run the Inertia SSR server and make
sure `inertia.ssr.enabled` and its bundle path are correct.

## Widget state does not update after Livewire change

Confirm the package's `open-a11y-laravel.js` helper is loaded. The component
dispatches `open-a11y:update`; the helper owns the remount.

## Duplicate widgets

Use one mount per page. The core has one process-wide active widget session, but
multiple mount points can still be confusing. Remove redundant Blade/Livewire
components or wrapper mounts.

## PHP version errors

The package requires PHP 8.2+. The demo/CI uses PHP 8.4. Check `php -v` if
Composer fails on platform requirements.

## Build errors

```bash
pnpm install
pnpm exec vp check
pnpm build
composer test
```

For Vite+ peer warnings, keep the `vite` alias configured by the package and use
the installed Vite+ core.
