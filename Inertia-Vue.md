# Inertia Vue

The repository includes a full Inertia Vue 3 example at `/inertia-vue`.

![Inertia Vue demo](https://raw.githubusercontent.com/aotr/open-a11y-laravel/main/art/inertia-vue.png)

## Install

```bash
pnpm add @aotr/open-a11y @inertiajs/vue3 vue
```

## Entry

```ts
// resources/js/app.ts
import { createApp, h } from "vue";
import { createInertiaApp } from "@inertiajs/vue3";
import { AccessibilityEngine, localStorageAdapter } from "@aotr/open-a11y";
import { createAccessibilityPlugin } from "@aotr/open-a11y/vue";

const engine = new AccessibilityEngine({ storage: localStorageAdapter });

createInertiaApp({
  resolve: (name) => import(`./pages/${name}.vue`),
  setup({ el, App, props, plugin }) {
    createApp({ render: () => h(App, props) })
      .use(plugin)
      .use(createAccessibilityPlugin(engine))
      .mount(el);
  },
});
```

## Page

```vue
<script setup lang="ts">
import { A11yWidget } from "@aotr/open-a11y/vue";

defineProps<{ config: Record<string, unknown> }>();
</script>

<template>
  <h1>Your Inertia page</h1>
  <A11yWidget :options="{ config }" />
</template>
```

Laravel resolves the initial config and passes it as an Inertia prop. The Vue
composable and widget consume the same engine state.

Next: [Inertia Svelte](Inertia-Svelte)
