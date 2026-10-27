# Configuration

The package config lives in `config/open-a11y.php`.

```php
return [
    "position" => "bottom-right",
    "side" => "right",
    "offset" => [20, 20],
    "blur" => false,
    "button_size" => 56,
    "show_button" => true,
    "language" => "en",
    "menu_title" => "Accessibility options",
    "brand" => [
        "name" => null,
        "url" => null,
        "footer_text" => null,
        "primary" => "#0f6b4f",
        "primary_dark" => "#0a4a37",
        "accent" => "#d4a13a",
    ],
];
```

Publish it to your application:

```bash
php artisan vendor:publish --tag=open-a11y-config
```

## Precedence

1. Config passed to the Blade component or Livewire properties
2. Published package config
3. Runtime defaults

## Blade keys

| Key | Type |
| --- | --- |
| `position` / `side` | string |
| `offset` | `[int, int]` |
| `blur` / `showButton` | bool |
| `buttonSize` | int |
| `lang` | string |
| `brand` | array |
| `labels` | array |

## Livewire properties

`position`, `side`, `offsetX`, `offsetY`, `blur`, `buttonSize`, `showButton`,
`primary`, `primaryDark`, `accent`, `footerName`, `footerUrl`, `footerText`,
`menuTitle`, `language`, and `widgetKey`.

## Asset URL

Set `OPEN_A11Y_ASSET_URL` or `open-a11y.assets.url` when the bundle is served from
a CDN:

```dotenv
OPEN_A11Y_ASSET_URL=https://cdn.example.com/open-a11y
```

Next: [Assets](Assets)
