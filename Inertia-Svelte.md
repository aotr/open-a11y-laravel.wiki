# Inertia Svelte

The repository includes a full Inertia Svelte 5 example at `/inertia-svelte`.

![Inertia Svelte demo](https://raw.githubusercontent.com/aotr/open-a11y-laravel/main/art/inertia-svelte.png)

## Install

```bash
pnpm add @aotr/open-a11y @inertiajs/svelte svelte
```

## Entry

```ts
// resources/js/app.ts
import { createInertiaApp } from "@inertiajs/svelte";
import { mount } from "svelte";
import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";

const engine = new AccessibilityEngine({ storage: localStorageAdapter });

void engine.init().then(() =>
  createInertiaApp({
    resolve: (name) => import(`./pages/${name}.svelte`),
    setup({ el, App, props }) {
      mount(App, { target: el, props });
    },
  }),
);
```

## Page

```svelte
<script lang="ts">
  import { accessibilityWidget } from "@aotr/open-a11y/svelte";
  import { engine } from "./accessibility-engine";

  let { config } = $props();
  const widgetOptions = { engine, config };
</script>

<h1>Your Inertia page</h1>
<div use:accessibilityWidget={widgetOptions}></div>
```

Laravel resolves the initial config and passes it as an Inertia prop. The action
owns the widget lifecycle and destroys it when the node is removed.

Next: [Configuration](Configuration)
