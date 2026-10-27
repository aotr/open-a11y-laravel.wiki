# Inertia React

The repository includes a full Inertia React 19 example at `/inertia-react`.

![Inertia React demo](https://raw.githubusercontent.com/aotr/open-a11y-laravel/main/art/inertia-react.png)

## Install

```bash
pnpm add @aotr/open-a11y @inertiajs/react react react-dom
```

## Entry

```tsx
// resources/js/app.tsx
import { createInertiaApp } from "@inertiajs/react";
import { createRoot } from "react-dom/client";
import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";
import { AccessibilityProvider } from "@aotr/open-a11y/react";

const engine = new AccessibilityEngine({ storage: localStorageAdapter });

createInertiaApp({
  resolve: (name) => import(`./pages/${name}.tsx`),
  setup({ el, App, props }) {
    createRoot(el).render(
      <AccessibilityProvider engine={engine} autoInit>
        <App {...props} />
      </AccessibilityProvider>,
    );
  },
});
```

## Page

```tsx
import { AccessibilityWidget } from "@aotr/open-a11y/react";

export default function Welcome({ config }) {
  return (
    <>
      <h1>Your Inertia page</h1>
      <AccessibilityWidget config={config} />
    </>
  );
}
```

Laravel resolves the initial config and passes it as an Inertia prop. React can
override it for live customization; the engine state remains shared.

Next: [Inertia Vue](Inertia-Vue)
