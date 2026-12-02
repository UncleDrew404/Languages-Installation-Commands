# VUE.JS

A complete Vue.js guide and cheatsheet covering introduction, installation and setup (Vite & Vue CLI), project structure, CLI commands, template directives, component essentials, Vue 3 Composition API, reactivity, lifecycle hooks, routing, and state management.

## Table of Contents

1. [Introduction](#introduction)
    - [Core Concepts](#core-concepts)
2. [Installation and Setup](#installation-and-setup)
    - [Prerequisites](#prerequisites)
    - [Create a Vue 3 Project with Vite (Recommended)](#create-a-vue-3-project-with-vite-recommended)
    - [Legacy Vue CLI Setup](#legacy-vue-cli-setup)
    - [CDN Quick Prototype](#cdn-quick-prototype)
3. [Project Structure](#project-structure)
4. [Vue Commands](#vue-commands)
    - [Vite / Create-Vue Commands](#vite--create-vue-commands)
    - [Vue CLI Commands](#vue-cli-commands)
5. [Template Syntax & Directives](#template-syntax--directives)
    - [Directives (Most Used)](#directives-most-used)
    - [Shorthands & Modifiers](#shorthands--modifiers)
6. [Component Essentials](#component-essentials)
    - [Single File Component (SFC) Example](#single-file-component-sfc-example)
    - [Props, Events & Slots](#props-events--slots)
    - [Lifecycle Hooks](#lifecycle-hooks)
7. [Vue 3 Composition API & Reactivity](#vue-3-composition-api--reactivity)
    - [Using setup()](#using-setup)
    - [Using `<script setup>` (Recommended)](#using-script-setup-recommended)
    - [Reactivity API Reference](#reactivity-api-reference)
    - [Options API vs Composition API](#options-api-vs-composition-api)
8. [Routing & State Management](#routing--state-management)
    - [Vue Router](#vue-router)
    - [Pinia (State Management)](#pinia-state-management)
9. [Quick Cheatsheet](#quick-cheatsheet)

---

## Introduction

Vue.js (pronounced "view") is a progressive, open-source JavaScript framework created by Evan You for building user interfaces and single-page applications (SPAs). It builds on standard HTML, CSS, and JavaScript with a declarative, component-based programming model and a fine-grained reactivity system that automatically keeps the DOM in sync with application state.

Vue is designed to be incrementally adoptable—you can drop it into an existing static page for light interactivity, or scale it up into a full-featured frontend application with routing, state management, and server-side rendering (Nuxt).

### Core Concepts

| Concept | Description |
|:---|:---|
| Single File Component (`.vue`) | Encapsulates a component's HTML (`<template>`), logic (`<script>`), and CSS (`<style>`) in one file. |
| Reactivity | Automatically tracks JavaScript state changes (`ref`, `reactive`) and updates the DOM efficiently. |
| Directives | Special HTML attributes prefixed with `v-` (e.g., `v-if`, `v-for`, `v-model`) that apply reactive behavior to the DOM. |
| Composition API | Vue 3's function-based API (`ref`, `computed`, `watch`) for organizing and reusing logic cleanly across components. |
| Options API | Traditional object-based component syntax (`data`, `methods`, `computed`, `mounted`). |
| Props & Emits | One-way data flow: parents pass data down via `props`, and children communicate up via emitted events. |
| Slots | Placeholders (`<slot>`) that let parent components inject custom template content into child components. |
| Vue Router | Official routing library for mapping URLs to Vue components in SPAs. |
| Pinia | Official lightweight, type-safe state management library for Vue 3 (successor to Vuex). |

---

## Installation and Setup

### Prerequisites

Make sure **Node.js** (v18.3+ or current LTS) and `npm` are installed:

```bash
node -v
npm -v
```

### Create a Vue 3 Project with Vite (Recommended)

The official scaffolding tool `create-vue` sets up a fast Vite-powered Vue 3 project and prompts for TypeScript, Vue Router, Pinia, ESLint, and Prettier:

```bash
npm create vue@latest
cd <project-name>
npm install
npm run dev
```

### Legacy Vue CLI Setup

For older projects or workflows that still rely on `@vue/cli` (note: Vue CLI is in maintenance mode in favor of Vite/`create-vue`):

```bash
npm install -g @vue/cli
vue create <project-name>
cd <project-name>
npm run serve
```

### CDN Quick Prototype

Use Vue directly in an HTML file with no build step:

```html
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>

<div id="app">
  <button @click="count++">Count is: {{ count }}</button>
</div>

<script>
  const { createApp, ref } = Vue;

  createApp({
    setup() {
      const count = ref(0);
      return { count };
    },
  }).mount('#app');
</script>
```

---

## Project Structure

A typical Vue 3 + Vite project layout:

```text
my-vue-app/
├── public/                 # Static assets served as-is
├── src/
│   ├── assets/             # Images, fonts, global CSS processed by Vite
│   ├── components/         # Reusable UI components
│   ├── views/              # Page-level components mapped to routes
│   ├── router/             # Vue Router configuration (index.js / index.ts)
│   ├── stores/             # Pinia state stores
│   ├── App.vue             # Root Vue component
│   └── main.js             # App entry point (createApp + mount)
├── index.html              # HTML entry template
├── package.json            # Dependencies and npm scripts
└── vite.config.js          # Vite & Vue plugin configuration
```

---

## Vue Commands

### Vite / Create-Vue Commands

| Command | Description |
|:---|:---|
| `npm create vue@latest` | Scaffold a new Vue 3 + Vite project interactively. |
| `npm install` | Install all project dependencies from `package.json`. |
| `npm run dev` | Start the local Vite development server with HMR. |
| `npm run build` | Bundle and minify the app into `dist/` for production. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run ESLint checks across the project. |
| `npm install vue-router` | Add Vue Router to an existing project. |
| `npm install pinia` | Add Pinia state management to an existing project. |
| `npm outdated` | Check for outdated packages. |
| `npm update` | Update dependencies within semver ranges. |

### Vue CLI Commands

| Command | Description |
|:---|:---|
| `npm install -g @vue/cli` | Install Vue CLI globally. |
| `vue create <project>` | Create a new Vue project. |
| `cd <project>` | Go into the project directory. |
| `npm run serve` | Start the Vue CLI development server. |
| `npm run build` | Build the project for production. |
| `npm run lint` | Run ESLint checks. |
| `vue add router` | Add Vue Router (SPA routing). |
| `vue add vuex` | Add Vuex (legacy state management). |
| `vue ui` | Launch Vue GUI for project management. |
| `vue info` | Display system info and debug CLI issues. |

---

## Template Syntax & Directives

### Directives (Most Used)

| Directive | Usage | Notes |
|:---|:---|:---|
| `v-if` | `<div v-if="show">...</div>` | Conditional rendering (adds/removes element from DOM). |
| `v-else-if` | `<div v-else-if="type === 'B'">...</div>` | Chained conditional branch after `v-if`. |
| `v-else` | `<div v-else>...</div>` | Alternative block if preceding `v-if` / `v-else-if` is false. |
| `v-show` | `<div v-show="isOpen">...</div>` | Toggles CSS `display: none` (keeps element in DOM). |
| `v-for` | `<li v-for="item in items" :key="item.id">{{ item.name }}</li>` | Loop through arrays/objects (always include `:key`). |
| `v-model` | `<input v-model="text" />` | Two-way data binding on form inputs and components. |
| `v-bind` | `<img :src="imageUrl" :alt="title" />` | Bind an attribute or prop dynamically (shorthand `:`). |
| `v-on` | `<button @click="handleClick">Click</button>` | Listen to DOM or component events (shorthand `@`). |
| `v-slot` | `<template #header>...</template>` | Provide content for named or scoped slots (shorthand `#`). |
| `v-html` | `<div v-html="rawHtml"></div>` | Render raw HTML (only use with trusted content to avoid XSS). |
| `v-once` | `<span v-once>{{ title }}</span>` | Render element once and skip future reactivity updates. |

### Shorthands & Modifiers

| Syntax | Meaning | Example |
|:---|:---|:---|
| `{{ expr }}` | Text interpolation | `<p>{{ count * 2 }}</p>` |
| `:attr` | Shorthand for `v-bind:attr` | `<button :disabled="isLoading">` |
| `@event` | Shorthand for `v-on:event` | `<form @submit.prevent="onSubmit">` |
| `#name` | Shorthand for `v-slot:name` | `<template #footer>...</template>` |
| `.prevent` / `.stop` | Call `event.preventDefault()` / `stopPropagation()` | `@click.stop="select"` |
| `.enter` / `.esc` | Trigger only on specific keyboard keys | `@keyup.enter="submit"` |
| `.trim` / `.number` / `.lazy` | Transform or defer `v-model` updates | `<input v-model.trim="username" />` |

---

## Component Essentials

| Feature | Usage |
|:---|:---|
| Props | Pass data to child: `defineProps(['name'])` (or Options API `props: ['name']`) |
| Events | Emit to parent: `emit('save', payload)` (or Options API `this.$emit('event')`) |
| Slots | `<slot></slot>` for content injection |
| Single File Components | `.vue` with `<template>`, `<script>`, and `<style scoped>` |
| Lifecycle Hooks | `onMounted`, `onUpdated`, `onUnmounted` (Options API: `created`, `mounted`, `updated`, `beforeUnmount`) |

### Single File Component (SFC) Example

```vue
<script setup>
import { ref } from 'vue';

const count = ref(0);
</script>

<template>
  <button class="btn" @click="count++">
    Clicked {{ count }} times
  </button>
</template>

<style scoped>
.btn {
  padding: 0.5rem 1rem;
  border-radius: 6px;
}
</style>
```

### Props, Events & Slots

```vue
<!-- ChildCard.vue -->
<script setup>
const props = defineProps({
  title: { type: String, required: true },
  active: { type: Boolean, default: false },
});

const emit = defineEmits(['close']);
</script>

<template>
  <section class="card">
    <header>
      <h3>{{ props.title }}</h3>
      <button @click="emit('close', props.title)">Close</button>
    </header>

    <!-- Default slot with fallback content -->
    <slot>No content provided.</slot>

    <!-- Named slot -->
    <footer>
      <slot name="footer" />
    </footer>
  </section>
</template>
```

Usage in a parent component:

```vue
<ChildCard title="Notifications" :active="true" @close="handleClose">
  <p>You have 3 unread messages.</p>
  <template #footer>
    <small>Updated just now</small>
  </template>
</ChildCard>
```

### Lifecycle Hooks

| Composition API (`<script setup>`) | Options API | When It Runs |
|:---|:---|:---|
| *(top-level code in `setup`)* | `beforeCreate` / `created` | Component instance is initialized (before DOM mount). |
| `onBeforeMount()` | `beforeMount` | Right before the component is mounted to the DOM. |
| `onMounted()` | `mounted` | After the component is mounted (safe to access DOM / fetch data). |
| `onBeforeUpdate()` | `beforeUpdate` | Right before the DOM updates due to reactive state changes. |
| `onUpdated()` | `updated` | After the DOM has been re-rendered. |
| `onBeforeUnmount()` | `beforeUnmount` | Right before the component instance is unmounted. |
| `onUnmounted()` | `unmounted` | After unmount (clean up timers, listeners, subscriptions). |

---

## Vue 3 Composition API & Reactivity

### Using setup()

```js
import { ref, reactive, computed } from 'vue';

export default {
  setup() {
    const count = ref(0);
    const state = reactive({ name: 'Vue' });
    const doubled = computed(() => count.value * 2);

    function increment() {
      count.value++;
    }

    return { count, state, doubled, increment };
  },
};
```

### Using `<script setup>` (Recommended)

`<script setup>` is compile-time syntactic sugar that automatically exposes top-level bindings and imports to the template with less boilerplate:

```vue
<script setup>
import { ref, reactive, computed, watch, onMounted } from 'vue';

const count = ref(0);
const state = reactive({ name: 'Vue' });
const doubled = computed(() => count.value * 2);

function increment() {
  count.value++;
}

watch(count, (newVal, oldVal) => {
  console.log(`Count changed from ${oldVal} to ${newVal}`);
});

onMounted(() => {
  console.log(`${state.name} component mounted`);
});
</script>
```

### Reactivity API Reference

| API | Description | Example |
|:---|:---|:---|
| `ref(val)` | Reactive wrapper for primitives or objects (access via `.value` in JS; auto-unwrapped in templates). | `const count = ref(0); count.value++` |
| `reactive(obj)` | Creates a deeply reactive proxy of an object or array. | `const user = reactive({ name: 'Ada' })` |
| `computed(fn)` | Cached derived reactive value that re-evaluates only when dependencies change. | `const total = computed(() => price.value * qty.value)` |
| `watch(src, cb)` | Runs a side effect when specific reactive source(s) change (provides old and new values). | `watch(query, (q) => fetchResults(q))` |
| `watchEffect(fn)` | Runs immediately and automatically re-runs whenever any reactive dependency inside it changes. | `watchEffect(() => console.log(count.value))` |
| `toRefs(obj)` | Converts properties of a `reactive` object into individual `ref`s so destructuring keeps reactivity. | `const { name } = toRefs(state)` |
| `readonly(obj)` | Returns a read-only proxy of a reactive object or ref. | `const safeState = readonly(state)` |
| `nextTick()` | Waits until the next DOM update flush completes. | `await nextTick()` |

### Options API vs Composition API

| Aspect | Options API | Composition API (`<script setup>`) |
|:---|:---|:---|
| Code Organization | Grouped by option type (`data`, `methods`, `computed`, `watch`) | Grouped by logical feature |
| Reuse Mechanism | Mixins (prone to naming collisions) | Composables (`useFetch()`, `useAuth()`) |
| TypeScript Support | Moderate | Excellent out of the box |
| Best Fit | Simple widgets, Vue 2 migrations, beginners | Medium-to-large apps and shared logic |

---

## Routing & State Management

### Vue Router

Define routes in `src/router/index.js`:

```js
import { createRouter, createWebHistory } from 'vue-router';
import HomeView from '../views/HomeView.vue';

const routes = [
  { path: '/', name: 'home', component: HomeView },
  {
    path: '/users/:id',
    name: 'user',
    component: () => import('../views/UserView.vue'), // lazy-loaded route
  },
];

export const router = createRouter({
  history: createWebHistory(),
  routes,
});
```

Use in components:

```vue
<script setup>
import { useRoute, useRouter } from 'vue-router';

const route = useRoute();   // access route.params.id, route.query
const router = useRouter(); // programmatic navigation

function goHome() {
  router.push({ name: 'home' });
}
</script>

<template>
  <nav>
    <RouterLink to="/">Home</RouterLink>
    <RouterLink :to="{ name: 'user', params: { id: 42 } }">Profile</RouterLink>
  </nav>
  <RouterView />
</template>
```

### Pinia (State Management)

Define a store in `src/stores/counter.js`:

```js
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0);
  const doubled = computed(() => count.value * 2);

  function increment() {
    count.value++;
  }

  return { count, doubled, increment };
});
```

Use the store inside any component:

```vue
<script setup>
import { storeToRefs } from 'pinia';
import { useCounterStore } from '@/stores/counter';

const store = useCounterStore();
const { count, doubled } = storeToRefs(store); // keeps reactivity when destructuring
</script>

<template>
  <button @click="store.increment()">
    {{ count }} (x2 = {{ doubled }})
  </button>
</template>
```

> **Note:** Vuex is the older state management library for Vue 2 / early Vue 3 projects. For all new Vue 3 applications, Pinia is the official recommendation.

---

## Quick Cheatsheet

| Task | Vue 3 Syntax |
|:---|:---|
| Create a new project | `npm create vue@latest` |
| Start dev server | `npm run dev` (Vite) / `npm run serve` (Vue CLI) |
| Reactive primitive | `const x = ref(0)` |
| Reactive object | `const obj = reactive({ a: 1 })` |
| Computed value | `const y = computed(() => x.value * 2)` |
| Conditional DOM | `v-if="cond"` / `v-else-if` / `v-else` |
| Toggle CSS visibility | `v-show="visible"` |
| Render a list | `v-for="item in list" :key="item.id"` |
| Dynamic attribute / class | `:href="url"` / `:class="{ active: isActive }"` |
| Event listener | `@click="handler"` / `@submit.prevent="save"` |
| Two-way binding | `v-model="value"` |
| Component props | `const props = defineProps({ title: String })` |
| Component events | `const emit = defineEmits(['update'])` |
| Two-way component binding | `const model = defineModel()` (Vue 3.4+) |
| Template ref (DOM access) | `<input ref="inputEl" />` + `useTemplateRef('inputEl')` (Vue 3.5+) |
| Run code after mount | `onMounted(() => { ... })` |
| Navigate programmatically | `router.push('/dashboard')` |
