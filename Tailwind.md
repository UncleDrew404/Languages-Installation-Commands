# TAILWIND CSS

A comprehensive Tailwind CSS cheatsheet with side-by-side raw CSS equivalents covering layout, Flexbox, Grid, spacing, sizing, typography, colors, borders, effects, transitions, responsive breakpoints, state variants, arbitrary values, and full component comparisons.

## Table of Contents

1. [Introduction](#introduction)
2. [Installation and Quick Setup](#installation-and-quick-setup)
3. [Layout](#layout)
    - [Display](#display)
    - [Position & Inset](#position--inset)
    - [Overflow & Visibility](#overflow--visibility)
    - [Box Sizing, Aspect Ratio & Object Fit](#box-sizing-aspect-ratio--object-fit)
4. [Flexbox & Grid](#flexbox--grid)
    - [Flexbox](#flexbox)
    - [Grid](#grid)
    - [Alignment & Justification](#alignment--justification)
    - [Gap](#gap)
5. [Spacing (Margin & Padding)](#spacing-margin--padding)
    - [Spacing Scale Reference](#spacing-scale-reference)
    - [Padding](#padding)
    - [Margin](#margin)
    - [Space Between](#space-between)
6. [Sizing (Width & Height)](#sizing-width--height)
    - [Width & Min/Max Width](#width--minmax-width)
    - [Height & Min/Max Height](#height--minmax-height)
    - [Size Shorthand](#size-shorthand)
7. [Typography](#typography)
    - [Font Family & Size](#font-family--size)
    - [Font Weight & Style](#font-weight--style)
    - [Alignment, Decoration & Transform](#alignment-decoration--transform)
    - [Line Height, Letter Spacing & Wrapping](#line-height-letter-spacing--wrapping)
8. [Colors & Backgrounds](#colors--backgrounds)
    - [Color Utilities & Opacity](#color-utilities--opacity)
    - [Background Properties](#background-properties)
    - [Gradients](#gradients)
9. [Borders, Outlines & Rings](#borders-outlines--rings)
    - [Border Width, Style & Color](#border-width-style--color)
    - [Border Radius](#border-radius)
    - [Divide, Outline & Ring](#divide-outline--ring)
10. [Effects & Filters](#effects--filters)
    - [Box Shadow & Opacity](#box-shadow--opacity)
    - [Filters & Backdrop Filters](#filters--backdrop-filters)
11. [Transitions, Transforms & Animations](#transitions-transforms--animations)
    - [Transitions](#transitions)
    - [Transforms](#transforms)
    - [Animations](#animations)
12. [Interactivity & Accessibility](#interactivity--accessibility)
13. [Responsive Design (Breakpoints)](#responsive-design-breakpoints)
14. [Pseudo-Classes, Pseudo-Elements & State Variants](#pseudo-classes-pseudo-elements--state-variants)
15. [Arbitrary Values, CSS Variables & Directives](#arbitrary-values-css-variables--directives)
16. [Side-by-Side Component Comparisons](#side-by-side-component-comparisons)

---

## Introduction

Tailwind CSS is a utility-first CSS framework that provides low-level utility classes directly in your HTML/JSX markup instead of writing custom CSS selectors for every component.

| Aspect | Tailwind CSS | Traditional CSS |
|:---|:---|:---|
| Approach | Compose small, single-purpose utility classes in markup | Write semantic class names and separate stylesheets |
| Naming | No need to invent class names (`flex items-center gap-4`) | Requires naming conventions (BEM, CSS Modules, etc.) |
| Specificity | Flat, predictable utility classes | Can suffer from cascade and specificity wars |
| Bundle Size | Automatically generates only the classes you actually use | Unused rules can accumulate over time |
| Design System | Built-in spacing, color, typography, and shadow scales | Must define scales manually via CSS variables |

> **Note on Tailwind v4 vs v3:** Core utility classes (`flex`, `p-4`, `text-sm`, `rounded-lg`, etc.) are consistent across v3 and v4. Where Tailwind v4 introduces updated syntax (such as CSS-first `@import "tailwindcss";`, `@theme`, or `bg-linear-to-*`), both forms are noted below.

---

## Installation and Quick Setup

### Vite (Tailwind CSS v4 — Recommended)

```bash
npm install tailwindcss @tailwindcss/vite
```

Add the plugin in `vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [tailwindcss()],
})
```

Import Tailwind in your main CSS file (e.g., `src/index.css`):

```css
@import "tailwindcss";
```

### Tailwind CLI

```bash
npm install tailwindcss @tailwindcss/cli
npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
```

### Play CDN (Quick Prototyping Only)

```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

---

## Layout

### Display

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `block` | `display: block;` |
| `inline-block` | `display: inline-block;` |
| `inline` | `display: inline;` |
| `flex` | `display: flex;` |
| `inline-flex` | `display: inline-flex;` |
| `grid` | `display: grid;` |
| `inline-grid` | `display: inline-grid;` |
| `contents` | `display: contents;` |
| `table` | `display: table;` |
| `hidden` | `display: none;` |

### Position & Inset

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `static` | `position: static;` |
| `fixed` | `position: fixed;` |
| `absolute` | `position: absolute;` |
| `relative` | `position: relative;` |
| `sticky` | `position: sticky;` |
| `inset-0` | `inset: 0px;` (`top: 0; right: 0; bottom: 0; left: 0;`) |
| `inset-x-0` | `left: 0px; right: 0px;` |
| `inset-y-0` | `top: 0px; bottom: 0px;` |
| `top-4` | `top: 1rem;` |
| `right-4` | `right: 1rem;` |
| `bottom-4` | `bottom: 1rem;` |
| `left-4` | `left: 1rem;` |
| `top-1/2` | `top: 50%;` |
| `z-0` / `z-10` / `z-50` | `z-index: 0;` / `10;` / `50;` |
| `z-auto` | `z-index: auto;` |

### Overflow & Visibility

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `overflow-auto` | `overflow: auto;` |
| `overflow-hidden` | `overflow: hidden;` |
| `overflow-clip` | `overflow: clip;` |
| `overflow-visible` | `overflow: visible;` |
| `overflow-scroll` | `overflow: scroll;` |
| `overflow-x-auto` | `overflow-x: auto;` |
| `overflow-y-hidden` | `overflow-y: hidden;` |
| `visible` | `visibility: visible;` |
| `invisible` | `visibility: hidden;` |
| `collapse` | `visibility: collapse;` |

### Box Sizing, Aspect Ratio & Object Fit

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `box-border` | `box-sizing: border-box;` |
| `box-content` | `box-sizing: content-box;` |
| `aspect-auto` | `aspect-ratio: auto;` |
| `aspect-square` | `aspect-ratio: 1 / 1;` |
| `aspect-video` | `aspect-ratio: 16 / 9;` |
| `object-contain` | `object-fit: contain;` |
| `object-cover` | `object-fit: cover;` |
| `object-fill` | `object-fit: fill;` |
| `object-none` | `object-fit: none;` |
| `object-center` | `object-position: center;` |
| `container` | Sets `max-width` to match the current responsive breakpoint |

---

## Flexbox & Grid

### Flexbox

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `flex-row` | `flex-direction: row;` |
| `flex-row-reverse` | `flex-direction: row-reverse;` |
| `flex-col` | `flex-direction: column;` |
| `flex-col-reverse` | `flex-direction: column-reverse;` |
| `flex-wrap` | `flex-wrap: wrap;` |
| `flex-nowrap` | `flex-wrap: nowrap;` |
| `flex-wrap-reverse` | `flex-wrap: wrap-reverse;` |
| `flex-1` | `flex: 1 1 0%;` |
| `flex-auto` | `flex: 1 1 auto;` |
| `flex-initial` | `flex: 0 1 auto;` |
| `flex-none` | `flex: none;` |
| `grow` / `grow-0` | `flex-grow: 1;` / `flex-grow: 0;` |
| `shrink` / `shrink-0` | `flex-shrink: 1;` / `flex-shrink: 0;` |
| `basis-1/2` | `flex-basis: 50%;` |
| `order-first` / `order-last` | `order: -9999;` / `order: 9999;` |
| `order-1` .. `order-12` | `order: 1;` .. `order: 12;` |

### Grid

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `grid-cols-1` | `grid-template-columns: repeat(1, minmax(0, 1fr));` |
| `grid-cols-3` | `grid-template-columns: repeat(3, minmax(0, 1fr));` |
| `grid-cols-12` | `grid-template-columns: repeat(12, minmax(0, 1fr));` |
| `grid-cols-none` | `grid-template-columns: none;` |
| `grid-cols-subgrid` | `grid-template-columns: subgrid;` |
| `grid-rows-3` | `grid-template-rows: repeat(3, minmax(0, 1fr));` |
| `col-span-2` | `grid-column: span 2 / span 2;` |
| `col-span-full` | `grid-column: 1 / -1;` |
| `col-start-2` | `grid-column-start: 2;` |
| `col-end-4` | `grid-column-end: 4;` |
| `row-span-2` | `grid-row: span 2 / span 2;` |
| `row-span-full` | `grid-row: 1 / -1;` |
| `grid-flow-row` | `grid-auto-flow: row;` |
| `grid-flow-col` | `grid-auto-flow: column;` |
| `grid-flow-dense` | `grid-auto-flow: dense;` |

### Alignment & Justification

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `justify-start` | `justify-content: flex-start;` |
| `justify-center` | `justify-content: center;` |
| `justify-end` | `justify-content: flex-end;` |
| `justify-between` | `justify-content: space-between;` |
| `justify-around` | `justify-content: space-around;` |
| `justify-evenly` | `justify-content: space-evenly;` |
| `items-start` | `align-items: flex-start;` |
| `items-center` | `align-items: center;` |
| `items-end` | `align-items: flex-end;` |
| `items-baseline` | `align-items: baseline;` |
| `items-stretch` | `align-items: stretch;` |
| `self-auto` / `self-start` / `self-center` / `self-end` | `align-self: auto;` / `flex-start;` / `center;` / `flex-end;` |
| `content-center` | `align-content: center;` |
| `content-between` | `align-content: space-between;` |
| `place-items-center` | `place-items: center;` |
| `place-content-center` | `place-content: center;` |
| `place-self-center` | `place-self: center;` |

### Gap

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `gap-0` | `gap: 0px;` |
| `gap-2` | `gap: 0.5rem;` (`8px`) |
| `gap-4` | `gap: 1rem;` (`16px`) |
| `gap-8` | `gap: 2rem;` (`32px`) |
| `gap-x-4` | `column-gap: 1rem;` |
| `gap-y-2` | `row-gap: 0.5rem;` |

---

## Spacing (Margin & Padding)

### Spacing Scale Reference

Tailwind's default spacing scale is based on `0.25rem` (`4px` when root `font-size` is `16px`).

| Scale Token | `rem` Value | `px` Equivalent |
|:---|:---|:---|
| `0` | `0px` | `0px` |
| `px` | `1px` | `1px` |
| `0.5` | `0.125rem` | `2px` |
| `1` | `0.25rem` | `4px` |
| `1.5` | `0.375rem` | `6px` |
| `2` | `0.5rem` | `8px` |
| `3` | `0.75rem` | `12px` |
| `4` | `1rem` | `16px` |
| `5` | `1.25rem` | `20px` |
| `6` | `1.5rem` | `24px` |
| `8` | `2rem` | `32px` |
| `10` | `2.5rem` | `40px` |
| `12` | `3rem` | `48px` |
| `16` | `4rem` | `64px` |
| `20` | `5rem` | `80px` |
| `24` | `6rem` | `96px` |
| `32` | `8rem` | `128px` |
| `64` | `16rem` | `256px` |

### Padding

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `p-4` | `padding: 1rem;` |
| `px-4` | `padding-inline: 1rem;` (`padding-left: 1rem; padding-right: 1rem;`) |
| `py-2` | `padding-block: 0.5rem;` (`padding-top: 0.5rem; padding-bottom: 0.5rem;`) |
| `pt-4` | `padding-top: 1rem;` |
| `pr-4` | `padding-right: 1rem;` |
| `pb-4` | `padding-bottom: 1rem;` |
| `pl-4` | `padding-left: 1rem;` |
| `ps-4` | `padding-inline-start: 1rem;` |
| `pe-4` | `padding-inline-end: 1rem;` |

### Margin

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `m-4` | `margin: 1rem;` |
| `mx-auto` | `margin-inline: auto;` (`margin-left: auto; margin-right: auto;`) |
| `my-6` | `margin-block: 1.5rem;` (`margin-top: 1.5rem; margin-bottom: 1.5rem;`) |
| `mt-4` | `margin-top: 1rem;` |
| `mr-4` | `margin-right: 1rem;` |
| `mb-4` | `margin-bottom: 1rem;` |
| `ml-4` | `margin-left: 1rem;` |
| `ms-4` | `margin-inline-start: 1rem;` |
| `me-4` | `margin-inline-end: 1rem;` |
| `-mt-4` | `margin-top: -1rem;` (prefix any margin with `-` for negative values) |

### Space Between

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `space-x-4` | Adds `margin-left: 1rem;` to every child except the first |
| `space-y-4` | Adds `margin-top: 1rem;` to every child except the first |

---

## Sizing (Width & Height)

### Width & Min/Max Width

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `w-0` / `w-16` / `w-64` | `width: 0px;` / `4rem;` / `16rem;` |
| `w-1/2` / `w-1/3` / `w-2/3` | `width: 50%;` / `33.333333%;` / `66.666667%;` |
| `w-full` | `width: 100%;` |
| `w-screen` | `width: 100vw;` |
| `w-dvw` | `width: 100dvw;` |
| `w-auto` | `width: auto;` |
| `w-min` / `w-max` / `w-fit` | `width: min-content;` / `max-content;` / `fit-content;` |
| `min-w-0` / `min-w-full` | `min-width: 0px;` / `100%;` |
| `max-w-sm` | `max-width: 24rem;` (`384px`) |
| `max-w-md` | `max-width: 28rem;` (`448px`) |
| `max-w-lg` | `max-width: 32rem;` (`512px`) |
| `max-w-xl` | `max-width: 36rem;` (`576px`) |
| `max-w-4xl` | `max-width: 56rem;` (`896px`) |
| `max-w-7xl` | `max-width: 80rem;` (`1280px`) |
| `max-w-full` / `max-w-none` | `max-width: 100%;` / `none;` |

### Height & Min/Max Height

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `h-0` / `h-10` / `h-64` | `height: 0px;` / `2.5rem;` / `16rem;` |
| `h-full` | `height: 100%;` |
| `h-screen` | `height: 100vh;` |
| `h-dvh` | `height: 100dvh;` (dynamic viewport height for mobile) |
| `h-auto` / `h-fit` | `height: auto;` / `fit-content;` |
| `min-h-0` / `min-h-full` | `min-height: 0px;` / `100%;` |
| `min-h-screen` | `min-height: 100vh;` |
| `max-h-screen` / `max-h-full` | `max-height: 100vh;` / `100%;` |

### Size Shorthand

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `size-6` | `width: 1.5rem; height: 1.5rem;` |
| `size-12` | `width: 3rem; height: 3rem;` |
| `size-full` | `width: 100%; height: 100%;` |

---

## Typography

### Font Family & Size

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `font-sans` | `font-family: ui-sans-serif, system-ui, sans-serif;` |
| `font-serif` | `font-family: ui-serif, Georgia, Cambria, serif;` |
| `font-mono` | `font-family: ui-monospace, SFMono-Regular, Menlo, monospace;` |
| `text-xs` | `font-size: 0.75rem; line-height: 1rem;` (`12px`) |
| `text-sm` | `font-size: 0.875rem; line-height: 1.25rem;` (`14px`) |
| `text-base` | `font-size: 1rem; line-height: 1.5rem;` (`16px`) |
| `text-lg` | `font-size: 1.125rem; line-height: 1.75rem;` (`18px`) |
| `text-xl` | `font-size: 1.25rem; line-height: 1.75rem;` (`20px`) |
| `text-2xl` | `font-size: 1.5rem; line-height: 2rem;` (`24px`) |
| `text-3xl` | `font-size: 1.875rem; line-height: 2.25rem;` (`30px`) |
| `text-4xl` | `font-size: 2.25rem; line-height: 2.5rem;` (`36px`) |
| `text-5xl` | `font-size: 3rem; line-height: 1;` (`48px`) |
| `text-6xl` | `font-size: 3.75rem; line-height: 1;` (`60px`) |

### Font Weight & Style

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `font-thin` | `font-weight: 100;` |
| `font-light` | `font-weight: 300;` |
| `font-normal` | `font-weight: 400;` |
| `font-medium` | `font-weight: 500;` |
| `font-semibold` | `font-weight: 600;` |
| `font-bold` | `font-weight: 700;` |
| `font-extrabold` | `font-weight: 800;` |
| `font-black` | `font-weight: 900;` |
| `italic` | `font-style: italic;` |
| `not-italic` | `font-style: normal;` |
| `tabular-nums` | `font-variant-numeric: tabular-nums;` |

### Alignment, Decoration & Transform

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `text-left` / `text-center` / `text-right` / `text-justify` | `text-align: left;` / `center;` / `right;` / `justify;` |
| `underline` | `text-decoration-line: underline;` |
| `overline` | `text-decoration-line: overline;` |
| `line-through` | `text-decoration-line: line-through;` |
| `no-underline` | `text-decoration-line: none;` |
| `underline-offset-4` | `text-underline-offset: 4px;` |
| `uppercase` | `text-transform: uppercase;` |
| `lowercase` | `text-transform: lowercase;` |
| `capitalize` | `text-transform: capitalize;` |
| `normal-case` | `text-transform: none;` |

### Line Height, Letter Spacing & Wrapping

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `leading-none` | `line-height: 1;` |
| `leading-tight` | `line-height: 1.25;` |
| `leading-snug` | `line-height: 1.375;` |
| `leading-normal` | `line-height: 1.5;` |
| `leading-relaxed` | `line-height: 1.625;` |
| `leading-loose` | `line-height: 2;` |
| `tracking-tighter` / `tracking-tight` | `letter-spacing: -0.05em;` / `-0.025em;` |
| `tracking-normal` | `letter-spacing: 0em;` |
| `tracking-wide` / `tracking-wider` | `letter-spacing: 0.025em;` / `0.05em;` |
| `truncate` | `overflow: hidden; text-overflow: ellipsis; white-space: nowrap;` |
| `line-clamp-2` | Clamps text to 2 lines with ellipsis (`-webkit-line-clamp: 2;`) |
| `whitespace-nowrap` | `white-space: nowrap;` |
| `whitespace-pre-wrap` | `white-space: pre-wrap;` |
| `text-balance` | `text-wrap: balance;` |
| `break-all` / `break-words` | `word-break: break-all;` / `overflow-wrap: break-word;` |

---

## Colors & Backgrounds

### Color Utilities & Opacity

Tailwind uses a numeric shade scale from `50` (lightest) through `500` (base) to `950` (darkest) across palettes like `slate`, `gray`, `zinc`, `neutral`, `red`, `orange`, `amber`, `yellow`, `green`, `emerald`, `teal`, `cyan`, `sky`, `blue`, `indigo`, `violet`, `purple`, `pink`, and `rose`.

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `text-black` / `text-white` | `color: #000000;` / `#ffffff;` |
| `text-gray-700` | `color: var(--color-gray-700);` (`#374151`) |
| `text-blue-600/80` | `color` at `80%` opacity |
| `text-current` | `color: currentColor;` |
| `bg-transparent` | `background-color: transparent;` |
| `bg-white` / `bg-slate-900` | `background-color: #ffffff;` / `#0f172a;` |
| `bg-black/50` | `background-color: rgb(0 0 0 / 0.5);` |
| `fill-current` / `stroke-current` | `fill: currentColor;` / `stroke: currentColor;` |

### Background Properties

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `bg-cover` | `background-size: cover;` |
| `bg-contain` | `background-size: contain;` |
| `bg-auto` | `background-size: auto;` |
| `bg-center` | `background-position: center;` |
| `bg-top` / `bg-bottom` | `background-position: top;` / `bottom;` |
| `bg-no-repeat` | `background-repeat: no-repeat;` |
| `bg-repeat` | `background-repeat: repeat;` |
| `bg-fixed` | `background-attachment: fixed;` |
| `bg-clip-text` | `background-clip: text;` |

### Gradients

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `bg-linear-to-r` (v4) / `bg-gradient-to-r` (v3) | `background-image: linear-gradient(to right, ...);` |
| `bg-linear-to-b` / `bg-linear-to-br` | `linear-gradient(to bottom, ...)` / `linear-gradient(to bottom right, ...)` |
| `from-indigo-500` | Starting gradient color stop |
| `via-purple-500` | Middle gradient color stop |
| `to-pink-500` | Ending gradient color stop |

Example:

```html
<!-- Tailwind -->
<div class="bg-linear-to-r from-indigo-500 via-purple-500 to-pink-500"></div>
```

```css
/* Equivalent CSS */
.gradient-box {
  background-image: linear-gradient(to right, #6366f1, #a855f7, #ec4899);
}
```

---

## Borders, Outlines & Rings

### Border Width, Style & Color

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `border` | `border-width: 1px;` |
| `border-0` / `border-2` / `border-4` | `border-width: 0px;` / `2px;` / `4px;` |
| `border-t` / `border-r` / `border-b` / `border-l` | `border-top/right/bottom/left-width: 1px;` |
| `border-x` / `border-y` | `border-inline-width: 1px;` / `border-block-width: 1px;` |
| `border-solid` / `border-dashed` / `border-dotted` / `border-none` | `border-style: solid;` / `dashed;` / `dotted;` / `none;` |
| `border-gray-300` | `border-color: var(--color-gray-300);` |
| `border-transparent` | `border-color: transparent;` |

### Border Radius

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `rounded-none` | `border-radius: 0px;` |
| `rounded-xs` / `rounded-sm` | `border-radius: 0.125rem;` (`2px`) / `0.25rem;` (`4px`) |
| `rounded-md` | `border-radius: 0.375rem;` (`6px`) |
| `rounded-lg` | `border-radius: 0.5rem;` (`8px`) |
| `rounded-xl` | `border-radius: 0.75rem;` (`12px`) |
| `rounded-2xl` | `border-radius: 1rem;` (`16px`) |
| `rounded-full` | `border-radius: 9999px;` |
| `rounded-t-lg` | `border-top-left-radius: 0.5rem; border-top-right-radius: 0.5rem;` |
| `rounded-tl-lg` | `border-top-left-radius: 0.5rem;` |

### Divide, Outline & Ring

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `divide-y` | Adds `border-top-width: 1px;` between stacked children |
| `divide-x` | Adds `border-left-width: 1px;` between horizontal children |
| `divide-gray-200` | Sets `border-color` of child dividers |
| `outline-none` | `outline-style: none;` |
| `outline-2` | `outline-width: 2px;` |
| `outline-offset-2` | `outline-offset: 2px;` |
| `ring-1` / `ring-2` / `ring-4` | Adds a `1px` / `2px` / `4px` `box-shadow` focus ring |
| `ring-blue-500` | Sets ring shadow color |
| `ring-offset-2` | Adds a `2px` gap between the element and the ring |

---

## Effects & Filters

### Box Shadow & Opacity

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `shadow-xs` / `shadow-sm` | Subtle elevation `box-shadow` |
| `shadow-md` | Medium elevation `box-shadow` |
| `shadow-lg` | Large elevation `box-shadow` |
| `shadow-xl` / `shadow-2xl` | Extra-large elevation `box-shadow` |
| `shadow-inner` | `box-shadow: inset 0 2px 4px 0 rgb(0 0 0 / 0.05);` |
| `shadow-none` | `box-shadow: none;` |
| `opacity-0` | `opacity: 0;` |
| `opacity-25` / `opacity-50` / `opacity-75` | `opacity: 0.25;` / `0.5;` / `0.75;` |
| `opacity-100` | `opacity: 1;` |
| `mix-blend-multiply` | `mix-blend-mode: multiply;` |

### Filters & Backdrop Filters

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `blur-sm` / `blur-md` / `blur-lg` | `filter: blur(4px);` / `blur(12px);` / `blur(16px);` |
| `blur-none` | `filter: blur(0);` |
| `brightness-50` / `brightness-110` | `filter: brightness(.5);` / `brightness(1.1);` |
| `contrast-125` | `filter: contrast(1.25);` |
| `grayscale` / `grayscale-0` | `filter: grayscale(100%);` / `grayscale(0);` |
| `invert` | `filter: invert(100%);` |
| `drop-shadow-md` | `filter: drop-shadow(...);` |
| `backdrop-blur-sm` / `backdrop-blur-md` | `backdrop-filter: blur(4px);` / `blur(12px);` |

---

## Transitions, Transforms & Animations

### Transitions

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `transition` | Transitions `color`, `background-color`, `border-color`, `opacity`, `box-shadow`, `transform`, `filter` (`150ms`) |
| `transition-all` | `transition-property: all; transition-duration: 150ms;` |
| `transition-colors` | Transitions color-related properties (`150ms`) |
| `transition-opacity` | `transition-property: opacity; transition-duration: 150ms;` |
| `transition-transform` | `transition-property: transform; transition-duration: 150ms;` |
| `transition-none` | `transition-property: none;` |
| `duration-75` / `duration-150` / `duration-300` / `duration-500` | `transition-duration: 75ms;` / `150ms;` / `300ms;` / `500ms;` |
| `ease-linear` / `ease-in` / `ease-out` / `ease-in-out` | `transition-timing-function: linear;` / `ease-in;` / `ease-out;` / `ease-in-out;` |
| `delay-150` / `delay-300` | `transition-delay: 150ms;` / `300ms;` |

### Transforms

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `scale-95` / `scale-100` / `scale-105` | `scale: 95%;` / `100%;` / `105%;` |
| `scale-x-50` / `scale-y-125` | `transform: scaleX(0.5);` / `scaleY(1.25);` |
| `rotate-45` / `rotate-90` / `rotate-180` | `rotate: 45deg;` / `90deg;` / `180deg;` |
| `-rotate-45` | `rotate: -45deg;` |
| `translate-x-4` / `-translate-x-1/2` | `translate: 1rem 0;` / `translate: -50% 0;` |
| `translate-y-2` / `-translate-y-1/2` | `translate: 0 0.5rem;` / `translate: 0 -50%;` |
| `skew-x-6` / `skew-y-6` | `transform: skewX(6deg);` / `skewY(6deg);` |
| `origin-center` / `origin-top-left` | `transform-origin: center;` / `top left;` |

### Animations

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `animate-none` | `animation: none;` |
| `animate-spin` | Continuous 360-degree linear rotation (`1s linear infinite`) |
| `animate-ping` | Scales up and fades out like a radar ping (`1s cubic-bezier(0, 0, 0.2, 1) infinite`) |
| `animate-pulse` | Gently fades opacity in and out (`2s cubic-bezier(0.4, 0, 0.6, 1) infinite`) |
| `animate-bounce` | Bounces vertically (`1s infinite`) |

---

## Interactivity & Accessibility

| Tailwind Class | CSS Equivalent |
|:---|:---|
| `cursor-pointer` | `cursor: pointer;` |
| `cursor-default` | `cursor: default;` |
| `cursor-not-allowed` | `cursor: not-allowed;` |
| `cursor-wait` / `cursor-grab` | `cursor: wait;` / `grab;` |
| `pointer-events-none` / `pointer-events-auto` | `pointer-events: none;` / `auto;` |
| `select-none` / `select-text` / `select-all` | `user-select: none;` / `text;` / `all;` |
| `resize-none` / `resize-y` / `resize` | `resize: none;` / `vertical;` / `both;` |
| `scroll-smooth` | `scroll-behavior: smooth;` |
| `snap-x` / `snap-mandatory` / `snap-center` | `scroll-snap-type: x ...;` / `scroll-snap-align: center;` |
| `appearance-none` | `appearance: none;` |
| `accent-blue-600` | `accent-color: var(--color-blue-600);` |
| `sr-only` | Visually hides an element while keeping it accessible to screen readers |
| `not-sr-only` | Reverses `sr-only` (useful at larger breakpoints, e.g., `sr-only sm:not-sr-only`) |

---

## Responsive Design (Breakpoints)

Tailwind is **mobile-first**: unprefixed classes apply to all screen sizes, while prefixed classes apply at that breakpoint **and above**.

| Prefix | Minimum Width | Equivalent CSS Media Query |
|:---|:---|:---|
| *(none)* | `0px` | Applies to all viewports |
| `sm:` | `40rem` (`640px`) | `@media (width >= 40rem) { ... }` |
| `md:` | `48rem` (`768px`) | `@media (width >= 48rem) { ... }` |
| `lg:` | `64rem` (`1024px`) | `@media (width >= 64rem) { ... }` |
| `xl:` | `80rem` (`1280px`) | `@media (width >= 80rem) { ... }` |
| `2xl:` | `96rem` (`1536px`) | `@media (width >= 96rem) { ... }` |

### Max-Width & Container Queries

| Tailwind Variant | CSS Equivalent |
|:---|:---|
| `max-sm:` / `max-md:` / `max-lg:` | `@media (width < 40rem)` / `< 48rem` / `< 64rem` |
| `md:max-lg:` | `@media (48rem <= width < 64rem)` (targets a specific range) |
| `@container` | `container-type: inline-size;` |
| `@md:flex-row` | `@container (width >= 28rem) { flex-direction: row; }` |

Example:

```html
<!-- 1 column on mobile, 2 on md+, 4 on lg+ -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6"></div>
```

---

## Pseudo-Classes, Pseudo-Elements & State Variants

Prefix any utility class with a variant (variants can also be stacked, e.g., `dark:md:hover:bg-blue-600`).

### Interactive & Form States

| Tailwind Variant | CSS Equivalent |
|:---|:---|
| `hover:bg-blue-700` | `&:hover { background-color: ...; }` |
| `focus:outline-none` | `&:focus { outline-style: none; }` |
| `focus-visible:ring-2` | `&:focus-visible { ... }` |
| `focus-within:border-blue-500` | `&:focus-within { ... }` |
| `active:scale-95` | `&:active { scale: 95%; }` |
| `visited:text-purple-600` | `&:visited { ... }` |
| `disabled:opacity-50` | `&:disabled { opacity: 0.5; }` |
| `checked:bg-blue-600` | `&:checked { ... }` |
| `invalid:border-red-500` | `&:invalid { ... }` |

### Structural & Relational States

| Tailwind Variant | CSS Equivalent |
|:---|:---|
| `first:pt-0` / `last:pb-0` | `&:first-child` / `&:last-child` |
| `odd:bg-gray-50` / `even:bg-white` | `&:nth-child(odd)` / `&:nth-child(even)` |
| `empty:hidden` | `&:empty { display: none; }` |
| `has-[:checked]:bg-blue-50` | `&:has(:checked) { ... }` |
| `group` + `group-hover:text-white` | `.group:hover .group-hover\:text-white { ... }` (style child on parent hover) |
| `peer` + `peer-checked:block` | `.peer:checked ~ .peer-checked\:block { ... }` (style sibling on peer state) |

### Pseudo-Elements & Media Variants

| Tailwind Variant | CSS Equivalent |
|:---|:---|
| `before:content-['']` | `&::before { content: ''; }` |
| `after:content-['*']` | `&::after { content: '*'; }` |
| `placeholder:text-gray-400` | `&::placeholder { color: ...; }` |
| `selection:bg-blue-200` | `&::selection { background-color: ...; }` |
| `file:mr-4` | `&::file-selector-button { margin-right: 1rem; }` |
| `marker:text-blue-500` | `&::marker { color: ...; }` |
| `dark:bg-slate-900` | `@media (prefers-color-scheme: dark)` (or `.dark` class selector) |
| `motion-reduce:transition-none` | `@media (prefers-reduced-motion: reduce)` |
| `print:hidden` | `@media print { display: none; }` |

---

## Arbitrary Values, CSS Variables & Directives

When you need a one-off value outside Tailwind's built-in scale, use square brackets `[...]`.

| Tailwind Syntax | CSS Equivalent |
|:---|:---|
| `w-[342px]` | `width: 342px;` |
| `bg-[#1da1f2]` | `background-color: #1da1f2;` |
| `text-[clamp(1rem,2vw,1.5rem)]` | `font-size: clamp(1rem, 2vw, 1.5rem);` |
| `grid-cols-[200px_1fr_auto]` | `grid-template-columns: 200px 1fr auto;` (underscores become spaces) |
| `[mask-type:luminance]` | `mask-type: luminance;` (arbitrary CSS property) |
| `bg-(--brand-color)` (v4) / `bg-[var(--brand-color)]` | `background-color: var(--brand-color);` |
| `p-4!` (v4) / `!p-4` (v3) | `padding: 1rem !important;` |

### Useful Tailwind CSS Directives

```css
@import "tailwindcss";

/* Customize design tokens (Tailwind v4) */
@theme {
  --color-brand: #2563eb;
  --font-display: "Inter", sans-serif;
}

/* Reuse a group of utilities in custom CSS */
.btn-primary {
  @apply inline-flex items-center justify-center rounded-lg bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700;
}

/* Register a custom utility (Tailwind v4) */
@utility content-auto {
  content-visibility: auto;
}
```

---

## Side-by-Side Component Comparisons

### 1. Centered Page Container

**Tailwind CSS**

```html
<main class="flex min-h-screen items-center justify-center bg-slate-100 p-6">
  <div class="w-full max-w-md rounded-xl bg-white p-8 shadow-lg">
    Centered Content
  </div>
</main>
```

**Equivalent CSS**

```css
.page {
  display: flex;
  min-height: 100vh;
  align-items: center;
  justify-content: center;
  background-color: #f1f5f9;
  padding: 1.5rem;
}

.box {
  width: 100%;
  max-width: 28rem;
  border-radius: 0.75rem;
  background-color: #ffffff;
  padding: 2rem;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
}
```

---

### 2. Interactive Primary Button

**Tailwind CSS**

```html
<button
  class="inline-flex cursor-pointer items-center gap-2 rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white transition-colors duration-200 hover:bg-blue-700 focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2 active:scale-95 disabled:cursor-not-allowed disabled:opacity-50"
>
  Save Changes
</button>
```

**Equivalent CSS**

```css
.btn-primary {
  display: inline-flex;
  cursor: pointer;
  align-items: center;
  gap: 0.5rem;
  border-radius: 0.5rem;
  background-color: #2563eb;
  padding: 0.5rem 1rem;
  font-size: 0.875rem;
  line-height: 1.25rem;
  font-weight: 600;
  color: #ffffff;
  transition: color 200ms, background-color 200ms, border-color 200ms;
}

.btn-primary:hover {
  background-color: #1d4ed8;
}

.btn-primary:focus-visible {
  box-shadow: 0 0 0 2px #ffffff, 0 0 0 4px #3b82f6;
}

.btn-primary:active {
  transform: scale(0.95);
}

.btn-primary:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}
```

---

### 3. Responsive Card Grid

**Tailwind CSS**

```html
<section class="mx-auto grid max-w-6xl grid-cols-1 gap-6 p-6 md:grid-cols-2 lg:grid-cols-3">
  <article class="overflow-hidden rounded-xl border border-gray-200 bg-white shadow-sm transition hover:shadow-md">
    <img src="cover.jpg" alt="Cover" class="aspect-video w-full object-cover" />
    <div class="space-y-2 p-5">
      <h2 class="text-lg font-bold text-gray-900">Card Title</h2>
      <p class="line-clamp-2 text-sm text-gray-600">
        A short card description that cleanly truncates after two lines.
      </p>
    </div>
  </article>
</section>
```

**Equivalent CSS**

```css
.card-grid {
  margin-inline: auto;
  display: grid;
  max-width: 72rem;
  grid-template-columns: repeat(1, minmax(0, 1fr));
  gap: 1.5rem;
  padding: 1.5rem;
}

@media (width >= 48rem) {
  .card-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (width >= 64rem) {
  .card-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

.card {
  overflow: hidden;
  border-radius: 0.75rem;
  border: 1px solid #e5e7eb;
  background-color: #ffffff;
  box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  transition: box-shadow 150ms ease;
}

.card:hover {
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
}

.card-img {
  aspect-ratio: 16 / 9;
  width: 100%;
  object-fit: cover;
}

.card-body {
  padding: 1.25rem;
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #111827;
  margin-bottom: 0.5rem;
}

.card-desc {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
  font-size: 0.875rem;
  color: #4b5563;
}
```
