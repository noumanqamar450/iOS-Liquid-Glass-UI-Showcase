**[Home](README.md)** | **[AI Prompting](PROMPT.md)** | **[Skill](skill.md)** | **[Demo](https://noumanqamar450.github.io/iOS-Liquid-Glass-UI-Showcase/)**
# iOS Liquid Glass UI — CSS & SVG Refraction Showcase

A zero-dependency, single-file implementation of the **iOS 26 Liquid Glass** aesthetic using pure HTML, CSS, and JavaScript. It combines universal frosted-glass CSS with real-time, mathematically generated **SVG `feDisplacementMap` optical refraction** on Chromium browsers.

---

## Table of Contents

1. [Overview & Features](#overview--features)
2. [Architecture: The 3-Layer Liquid Glass Engine](#architecture-the-3-layer-liquid-glass-engine)
3. [Quick Start](#quick-start)
4. [Applying Liquid Glass to Custom Elements](#applying-liquid-glass-to-custom-elements)
5. [Component Reference](#component-reference)
6. [Design Tokens & Customization](#design-tokens--customization)
7. [JavaScript Engine API](#javascript-engine-api)
8. [Accessibility & Keyboard Navigation](#accessibility--keyboard-navigation)
9. [Browser Support & Graceful Degradation](#browser-support--graceful-degradation)
10. [Performance Considerations](#performance-considerations)

---

## Overview & Features

- **Real Optical Edge Refraction:** Uses a Signed Distance Function (SDF) on an offscreen `<canvas>` to bend background pixels inward along rounded bezels.
- **Pointer-Tracking Specular Glint:** Subtle radial highlight (`--mx`, `--my`) follows the user's cursor across every glass surface.
- **iOS Spring Physics:** Elastic press/morph transitions using `cubic-bezier(0.34, 1.56, 0.64, 1)`.
- **Complete iOS Control Set:**
  - Pill, secondary, tinted accent, destructive, and circular icon buttons.
  - Recessed-track iOS switches with overhanging refracting lens knobs and horizontal elastic stretch on press.
  - Sliding-indicator Segmented Control and Floating Bottom Tab Bar.
  - Draggable Liquid Glass Loupe for inspecting refraction over any background.
- **Live Playground Controls:** Real-time **Scale** and **Bezel** sliders, **Dark Glass** mode toggle, and 3 high-contrast switchable backdrops (**Vibrant Mesh**, **Architectural Grid**, **Deep Aurora**).

---

## Architecture: The 3-Layer Liquid Glass Engine

The visual effect is built in three progressive layers so it looks great everywhere and unlocks true optical refraction where supported:

### Layer 1: Universal CSS Glass
Every `.liquid-glass` element receives:
- Semi-transparent tint (`--glass-bg`)
- `backdrop-filter: blur(6px) saturate(160%)`
- Multi-layered inset `box-shadow` simulating top/bottom specular rims and a crisp 1px hairline border
- A `::before` pseudo-element rendering a radial gradient anchored at `var(--mx, 50%) var(--my, 0%)`

### Layer 2: Dynamic SVG `feDisplacementMap` (SDF Canvas)
For each element marked with `data-liquid-glass`, the engine:
1. Measures the element's rendered `width`, `height`, and `border-radius`.
2. Computes a **rounded-rectangle Signed Distance Function (SDF)** pixel-by-pixel on an offscreen `<canvas>`.
3. Leaves the flat interior neutral grey (`R=128, G=128`) so text remains sharp and undistorted.
4. Applies a squared optical falloff ($t^2$) along the rim bezel, encoding the inward surface normal into the **Red (X)** and **Green (Y)** channels.
5. Injects a unique `<filter id="lg-filter-N">` containing `<feImage>` + `<feDisplacementMap>` into the hidden `#lg-svg-defs` SVG.

### Layer 3: Chromium Progressive Enhancement
Because `backdrop-filter: url(#svg-filter)` is currently supported in Chromium-based browsers, the engine checks:

```js
const isChromium =
  navigator.userAgentData?.brands?.some((b) => b.brand === "Chromium") ?? false;
```

- **Chromium:** Applies `backdrop-filter: url(#lg-filter-N) blur(1px) saturate(160%)` and adds the `.is-refracting` class.
- **Safari / Firefox:** Skips canvas/SVG generation and cleanly renders Layer 1 (frosted CSS glass + specular sheen).

---

## Quick Start

No build step or package manager is required.

1. Download or copy `index.html`.
2. Open `index.html` directly in any modern browser (use **Chrome**, **Edge**, **Brave**, or **Arc** to see live SVG optical refraction).
3. Use the header controls to switch backdrops or adjust **Scale** (refraction intensity) and **Bezel** (rim thickness).

---

## Applying Liquid Glass to Custom Elements

To turn any HTML element into a refracting Liquid Glass surface, add the `.liquid-glass` class and the `data-liquid-glass` attribute:

```html
<div class="liquid-glass" data-liquid-glass style="border-radius: 24px; padding: 20px;">
  <h3>Custom Glass Card</h3>
  <p>Automatically tracked by ResizeObserver and pointer specular sheen.</p>
</div>
```

> **Note:** Always set an explicit `border-radius` (e.g., `20px`, `999px`, or `50%`). The SDF generator reads `getComputedStyle(el).borderTopLeftRadius` to match the refraction bezel to your element's corners.

---

## Component Reference

### 1. Liquid Glass Buttons
- **Base class:** `.lg-btn.liquid-glass`
- **Variants:**
  - `.lg-btn-primary` — Animated trailing arrow on hover.
  - `.lg-btn-blue` — iOS Accent Blue tinted glass.
  - `.lg-btn-red` — iOS Destructive Red tinted glass.
  - `.lg-icon-btn` — `52px × 52px` circular icon button.
- **Toast helper:** Add `data-toast="Your message"` to trigger the floating glass toast on click.

```html
<button type="button" class="lg-btn lg-btn-blue liquid-glass" data-liquid-glass data-toast="Saved!">
  <span>Save Changes</span>
</button>
```

### 2. iOS Liquid Glass Switches
Uses a recessed translucent track (`.lg-switch`) with an overhanging refracting glass knob (`.lg-switch-knob`).

```html
<button
  type="button"
  class="lg-switch lg-focusable"
  role="switch"
  aria-checked="true"
  data-accent="blue"
  aria-label="Enable Feature"
>
  <span class="lg-switch-knob liquid-glass" data-liquid-glass></span>
</button>
```

- **Accent options:** Default (iOS Green), `data-accent="blue"`, `data-accent="indigo"`.
- **Dark Glass Mode:** The switch with `id="switch-dark-glass"` toggles `body.dark-glass-mode` globally.

### 3. Segmented Control
A pill container (`.lg-segmented`) with a sliding `.lg-segment-indicator` positioned dynamically via `offsetLeft` and `offsetWidth`.

```html
<div class="lg-segmented" id="segmented-control" role="tablist">
  <div class="lg-segment-indicator liquid-glass" id="segment-indicator" data-liquid-glass aria-hidden="true"></div>
  <button type="button" class="lg-segment-btn lg-focusable" role="tab" aria-selected="true" data-caption="All items">All</button>
  <button type="button" class="lg-segment-btn lg-focusable" role="tab" aria-selected="false" data-caption="Photos only">Photos</button>
</div>
```

### 4. Floating Bottom Tab Bar
Fixed to the bottom center of the viewport (`.floating-tabbar-dock`) with a 4-column grid, sliding `.lg-tab-indicator`, and optional notification badge (`.tab-badge`).

### 5. Draggable Liquid Glass Loupe
`#draggable-lens` uses Pointer Events (`pointerdown`, `pointermove`, `pointerup`, `setPointerCapture`) so it works smoothly with both mouse and touch screens while clamping within viewport bounds.

---

## Design Tokens & Customization

All visual properties are controlled via CSS custom properties in `:root`:

| Token | Default Value | Description |
| :--- | :--- | :--- |
| `--spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Bouncy iOS spring easing |
| `--glass-bg` | `rgb(255 255 255 / 0.12)` | Base translucent surface fill |
| `--glass-rim-top` | `rgb(255 255 255 / 0.65)` | Top specular rim highlight |
| `--glass-rim-bottom` | `rgb(255 255 255 / 0.15)` | Bottom rim reflection |
| `--glass-hairline` | `rgb(255 255 255 / 0.22)` | 1px inner border |
| `--glass-blur` | `6px` | Fallback CSS blur radius |
| `--glass-saturate` | `160%` | Backdrop color saturation boost |
| `--ios-blue` | `#0a84ff` | Primary accent color |
| `--ios-green` | `#30d158` | Default switch active color |
| `--ios-indigo` | `#5e5ce6` | Focus mode switch accent |
| `--ios-red` | `#ff453a` | Destructive / badge accent |

To enable **Dark Glass Mode** by default, add `class="dark-glass-mode"` to `<body>`.

---

## JavaScript Engine API

All logic is encapsulated inside an IIFE in `<script>` to avoid polluting the global scope:

- **`makeDisplacementMap(w, h, r, bezel)`**: Generates and returns a PNG data URL of the rounded-rectangle SDF displacement map.
- **`createFilterEntry(el)`**: Appends a `<filter>` node to `#lg-defs-root` and registers the element.
- **`updateFilterMap(entry, force)`**: Regenerates the displacement map only when dimensions, `border-radius`, or bezel settings change.
- **`initSlidingTabGroup(containerId, indicatorId, onSelect)`**: Reusable controller for both the Segmented Control and Floating Tab Bar, handling click, `ArrowLeft`/`ArrowRight` keyboard navigation, and window resize syncing.
- **`showToast(message)`**: Displays the non-blocking top glass toast notification for `2200ms`.

---

## Accessibility & Keyboard Navigation

- **Focus Rings:** All interactive controls use `:focus-visible` with a luminous iOS-style blue outer glow and crisp white inner ring.
- **ARIA Semantics:**
  - Switches use `role="switch"` and `aria-checked`, toggleable via `Space` or `Enter`.
  - Segmented Control and Tab Bar use `role="tablist"`, `role="tab"`, `aria-selected`, and roving `tabindex` with `ArrowLeft` / `ArrowRight` support.
  - Toast uses `role="status"` and `aria-live="polite"`.
- **User Preference Media Queries:**
  - `@media (prefers-reduced-transparency: reduce)` disables `backdrop-filter` and switches to a high-opacity dark surface (`rgb(28 32 46 / 0.92)`).
  - `@media (prefers-contrast: more)` increases border contrast to `2px` solid white (`0.85` alpha).

---

## Browser Support & Graceful Degradation

| Browser | Layer 1 (CSS Glass + Sheen) | Layer 2 & 3 (SVG Refraction) |
| :--- | :---: | :---: |
| **Chrome / Edge / Brave / Arc** | Full | Full |
| **Safari (macOS / iOS)** | Full | Graceful CSS Fallback |
| **Firefox** | Full | Graceful CSS Fallback |

---

## Performance Considerations

- **Debounced `ResizeObserver`:** Displacement maps are regenerated with a `45ms` debounce so resizing the window or animating layouts does not block the main thread.
- **Dimension Caching:** `updateFilterMap` caches `lastW`, `lastH`, and `lastR` per element to avoid redundant canvas draws.
- **Hardware-Accelerated Transitions:** Indicator slides, button presses, and switch stretches animate exclusively on `transform` and `opacity`.
