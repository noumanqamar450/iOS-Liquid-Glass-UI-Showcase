---
name: ios-liquid-glass-ui
description: Generates authentic iOS-style Liquid Glass UI controls (buttons, overhanging switch knobs, and sliding tab overlays) using a 3-layer CSS + SVG feDisplacementMap refraction engine. Use when the user asks for Liquid Glass, iOS glass buttons, optical refraction UI, or SVG displacement glass effects.
---

# iOS Liquid Glass UI Skill

Use this skill whenever building **Liquid Glass** interfaces in HTML/CSS/JS or web frameworks. Do **not** fall back to generic flat glassmorphism (`backdrop-filter: blur(12px)` on cards). Follow the 3-layer optical architecture and strict component rules below.

## Core Design Rules

1. **Controls Only (Never Glass Boxes):**
   - Apply the Liquid Glass effect strictly to **interactive controls** (buttons, icon buttons, overhanging switch knobs, sliding tab lens overlays, and draggable pills).
   - Keep page layouts, sections, and containers flat and open—**never** wrap sections in glass cards or boxes.
2. **High-Contrast Backdrop Required:**
   - Optical refraction is invisible over flat solid colors. When building a demo or showcase, place a high-contrast background (mesh with bold typography, architectural grid lines, or aurora dots) behind the controls.
3. **iOS Spring Physics:**
   - Use `cubic-bezier(0.34, 1.56, 0.64, 1)` for hover lifts, press states, sliding tab indicators, and switch knobs.
4. **Accessibility Built-In:**
   - Include ARIA roles (`role="switch"`, `role="tablist"`, `role="tab"`), keyboard navigation (`Space`/`Enter` for switches, `ArrowLeft`/`ArrowRight` for tabs), luminous `:focus-visible` rings, and `@media (prefers-reduced-transparency: reduce)` fallbacks.

---

## 3-Layer Liquid Glass Architecture

### Layer 1: Universal CSS Glass (All Browsers)
Apply `.liquid-glass` to every glass control:
- Low-opacity tint: `background: rgb(255 255 255 / 0.13);` (or `rgb(14 17 26 / 0.44)` for dark glass).
- Subtle blur & saturation: `backdrop-filter: blur(6px) saturate(160%);`.
- Inner rim highlights & shadow:
  ```css
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / 0.72),
    inset 0 -1px 0 rgb(255 255 255 / 0.18),
    inset 0 0 0 1px rgb(255 255 255 / 0.26),
    0 10px 28px rgb(0 0 0 / 0.28);
  ```
- Pointer-tracking specular sheen via `::before` radial gradient positioned at `var(--mx, 50%) var(--my, 0%)`, updated on `pointermove`.

### Layer 2: Dynamic SVG SDF Refraction (`feDisplacementMap`)
For each `[data-liquid-glass]` element:
1. Render a rounded-rectangle **Signed Distance Function (SDF)** on an offscreen `<canvas>` matching the element's `width`, `height`, and `borderRadius`.
2. Encode surface normals within the edge `bezel` (default `18px`) into the **Red (X)** and **Green (Y)** channels (`128` = neutral, `0..255` = displacement).
3. Inject a unique `<filter id="lg-filter-N">` into a hidden `<svg><defs>` containing:
   - `<feImage result="map" preserveAspectRatio="none" href="data:image/png;base64,..." />`
   - `<feDisplacementMap in="SourceGraphic" in2="map" scale="26" xChannelSelector="R" yChannelSelector="G" />`
4. Keep maps synced on size changes using a debounced `ResizeObserver` (~45ms).

### Layer 3: Chromium Progressive Enhancement
- Detect Chromium via `navigator.userAgentData?.brands?.some(b => b.brand === "Chromium") ?? false`.
- When true, apply `el.style.backdropFilter = \`url(#${id}) blur(1px) saturate(160%)\`` and lower base background opacity (`rgb(255 255 255 / 0.08)`) so the edge bending is crisp.
- On non-Chromium browsers (Safari/Firefox), gracefully retain Layer 1.

---

## Component Blueprints

### 1. Liquid Glass Buttons
- **Variants:** Primary pill, Subtle Clear, Tinted (iOS Blue `#0a84ff`, Emerald `#10b981`, Destructive Red `#ff453a`), Circular icon (`border-radius: 50%`), and Squircle icon (`border-radius: 17px`).
- **Motion:** Hover `translateY(-2px) scale(1.03)`; Active press `scale(0.94)`.

### 2. Switch Button with Overhanging Glass Knob
- **Track:** Matte recessed pill (`68px × 32px`, dark translucent background with inset shadow, **no glass**). Transitions to accent color (`#30d158`, `#bf5af2`, `#0a84ff`) when `aria-checked="true"`.
- **Knob Overlay:** Taller than the track (`42px × 42px`, `top: -5px`), styled with `.liquid-glass` and `data-liquid-glass`.
- **Liquid Stretch:** On `:active`, stretch horizontally (`scaleX(1.24) scaleY(0.92)`).

### 3. Segmented Control & Floating Bottom Tab Bar
- **Track:** Matte recessed pill container (**no glass** on the outer bar).
- **Sliding Lens Overlay:** A single `position: absolute` indicator element with `.liquid-glass` and `data-liquid-glass`. Animate its `width` and `transform: translateX(...)` to match the active tab's `offsetWidth` and `offsetLeft` using spring easing.
- Recalculate indicator geometry on `window.resize`.

---

## Default Tuning Parameters

| Parameter | Default | Recommended Range |
| :--- | :--- | :--- |
| `scale` (refraction strength) | `26` | `18` – `35` |
| `bezel` (curved rim width) | `18px` | `12px` – `24px` |
| `--glass-blur` (Layer 1) | `6px` | `4px` – `10px` |
| `--glass-saturate` | `160%` | `140%` – `180%` |

---

## Verification Checklist

Before finishing any Liquid Glass implementation, verify:
- [ ] No outer layout boxes, cards, or section containers have `.liquid-glass` or `backdrop-filter`.
- [ ] Pointer-tracking specular sheen (`--mx`, `--my`) responds smoothly on hover/move.
- [ ] Offscreen canvas SDF map generates cleanly without `0×0` canvas errors.
- [ ] Switch knobs overhang the matte track and stretch horizontally on `:active`.
- [ ] Tab indicators slide smoothly on click, `ArrowLeft`/`ArrowRight`, and window resize.
- [ ] `:focus-visible` and `prefers-reduced-transparency: reduce` styles are present.