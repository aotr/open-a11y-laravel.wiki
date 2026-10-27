# Livewire

The Livewire component exposes the widget configuration as typed public
properties. Changes are sent to the browser and remount the widget without
resetting the visitor's saved state.

## Basic

```blade
<livewire:open-a11y::widget />
```

## Customized

```blade
<livewire:open-a11y::widget
    position="bottom-right"
    side="right"
    :offset-x="24"
    :offset-y="24"
    :blur="true"
    :button-size="56"
    :show-button="true"
    primary="#0f6b4f"
    primary-dark="#0a4a37"
    accent="#d4a13a"
    footer-name="Acme"
    footer-url="https://acme.example"
    footer-text="Accessibility by Acme"
    menu-title="Accessibility options"
    language="en"
/>
```

## Reactive properties

| Property | Default |
| --- | --- |
| `position` | `bottom-right` |
| `side` | `right` |
| `offsetX` / `offsetY` | `20` |
| `blur` | `false` |
| `buttonSize` | `56` |
| `showButton` | `true` |
| `primary` / `primaryDark` / `accent` | package palette |
| `footerName` / `footerUrl` / `footerText` | `''` |
| `menuTitle` | `Accessibility options` |
| `language` | `en` |
| `widgetKey` | generated |

## Update event

On property changes the component dispatches:

```js
window.addEventListener("open-a11y:update", (event) => {
  console.log(event.detail.key, event.detail.config);
});
```

The package's auto-init script listens for the event and remounts the widget.
Engine state and `localStorage` preferences survive the remount.

## Reset

The workbench component also exposes `resetControls()`. Use the same pattern in
your own Livewire component to restore defaults and dispatch one update event.

Next: [Inertia React](Inertia-React)
