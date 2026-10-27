# Blade

The Blade component renders a mount element with the JSON config and includes
the published runtime scripts once per page.

## Basic

```blade
<x-open-a11y::widget />
```

## Config

```blade
<x-open-a11y::widget
    :config="[
        'position' => 'bottom-right',
        'side' => 'right',
        'offset' => [24, 24],
        'blur' => true,
        'buttonSize' => 56,
        'showButton' => true,
        'lang' => 'en',
        'brand' => [
            'name' => 'Acme',
            'url' => 'https://acme.example',
            'footerText' => 'Accessibility by Acme',
            'primary' => '#0f6b4f',
            'primaryDark' => '#0a4a37',
            'accent' => '#d4a13a',
        ],
        'labels' => [
            'widget.menuTitle' => 'Accessibility options',
        ],
    ]"
/>
```

The package resolves defaults from `config/open-a11y.php` and merges your array
over them.

## Stable key

Pass a key when your own JavaScript needs to target this instance:

```blade
<x-open-a11y::widget :config="$config" widget-key="site-widget" />
```

The auto-init script mounts from `data-open-a11y` elements. Calling the component
more than once creates more than one mount point; normally you want one per page.

## Published views

```bash
php artisan vendor:publish --tag=open-a11y-views
```

Publish views when you need to change the markup or script loading strategy.

Next: [Livewire](Livewire)
