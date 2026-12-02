# AI Prompting Guide: iOS Liquid Glass Effect (CSS + SVG)

A practical prompting handbook for generating authentic **iOS-style Liquid Glass UI components** using AI coding assistants. Unlike standard flat glassmorphism (`backdrop-filter: blur()`), true Liquid Glass uses **optical edge refraction**, **pointer-tracking specular highlights**, and **spring-physics micro-interactions**.

---

## 1. Why Standard Prompts Fail

If you simply ask an AI to *"make a liquid glass button"*, it will usually generate a generic frosted card with `backdrop-filter: blur(12px)` and a translucent background. To get real optical refraction, your prompt must explicitly specify the **3-Layer Liquid Glass Architecture**:

1. **Layer 1 — Universal CSS Glass (All Browsers):**
   - Low-opacity background tint, subtle blur + saturation (`saturate(160%)`), inner top/bottom rim highlights (`inset 0 1px 0`), and a pointer-tracking radial specular sheen (`::before` using `--mx` and `--my`).
2. **Layer 2 — Dynamic SVG Refraction (`feDisplacementMap`):**
   - An offscreen `<canvas>` generating a **Signed Distance Function (SDF)** displacement map for rounded rectangles/pills, encoding surface normals into the Red (`X`) and Green (`Y`) channels.
   - Attached to an SVG `<filter>` with `<feImage>` + `<feDisplacementMap>` and updated via a debounced `ResizeObserver`.
3. **Layer 3 — Progressive Enhancement (Chromium):**
   - Feature-detect Chromium (`navigator.userAgentData`) to apply `backdrop-filter: url(#filter-id) blur(1px) saturate(160%)` where SVG backdrop filters are supported, while falling back cleanly to Layer 1 on Safari/Firefox.

---

## 2. Golden Rules for Liquid Glass Prompts

Include these constraints in your prompts to keep the output clean, realistic, and interactive:

- **Glass on Controls Only (No Glass Boxes):** Explicitly state *"Apply the Liquid Glass effect strictly to interactive controls (buttons, switch knobs, sliding tab overlays)—never to outer layout boxes, cards, or section wrappers."*
- **High-Contrast Backdrops:** Refraction is invisible over a solid color. Always ask for a switchable high-contrast backdrop (e.g., vibrant mesh with bold typography, architectural grid lines, or aurora dots) directly behind the controls.
- **Tactile iOS Physics:** Specify spring easing (`cubic-bezier(0.34, 1.56, 0.64, 1)`), press-down scaling (`:active`), and horizontal liquid stretching on switch knobs.
- **Accessibility & Fallbacks:** Request `:focus-visible` luminous rings, `prefers-reduced-transparency: reduce`, and `prefers-contrast: more` media queries.

---

## 3. Master Prompt Template (Copy & Paste)

Use this prompt to generate a complete, self-contained HTML/CSS/JS Liquid Glass UI showcase in one shot:

```text
Create a self-contained single-file HTML/CSS/JS showcase of iOS-style Liquid Glass UI controls using a 3-layer CSS + SVG refraction engine.

ARCHITECTURE REQUIREMENTS:
1. Layer 1 (Universal CSS): Translucent glass surface with inset top/bottom rim highlights, hairline border, soft drop shadow, and a pointer-tracking radial specular sheen (--mx, --my on pointermove).
2. Layer 2 (SVG SDF Refraction): Use an offscreen <canvas> to compute a rounded-rectangle Signed Distance Function (SDF) displacement map encoding edge normals into R/G channels. Inject dynamic <filter><feImage><feDisplacementMap> into a hidden SVG <defs>, and keep dimensions synced with a debounced ResizeObserver.
3. Layer 3 (Progressive Enhancement): Detect Chromium via navigator.userAgentData to apply `backdrop-filter: url(#filter-id) blur(1px) saturate(160%)`. Fall back cleanly to Layer 1 on other browsers. Include live "Scale" and "Bezel" range sliders to tune refraction in real time.

STRICT DESIGN RULES:
- Apply the Liquid Glass effect ONLY to interactive controls (buttons, switch knobs, sliding tab overlays). Keep the page layout open and flat with NO glass boxes, cards, or container wrappers.
- Place a fixed, switchable high-contrast backdrop behind the page (Vibrant Mesh with large typography, Architectural Grid, and Deep Aurora) so edge refraction is clearly visible.
- Use iOS spring physics: cubic-bezier(0.34, 1.56, 0.64, 1).

COMPONENTS TO INCLUDE:
1. Buttons: Primary pill, subtle clear, tinted iOS Blue/Emerald/Red, and circular/squircle icon buttons (Play/Pause toggle, Heart pop animation).
2. Switches: Matte recessed tracks with taller, overhanging Liquid Glass lens knobs that stretch horizontally on :active press. Include a "Dark Glass Theme" toggle switch.
3. Segmented Control & Floating Bottom Tab Bar: Matte recessed tracks with sliding Liquid Glass lens overlays, smooth spring transitions, and ArrowLeft/ArrowRight keyboard navigation.
4. Draggable Glass Pill: A floating Liquid Glass pill that can be dragged anywhere over the backdrop to inspect real-time refraction.

ACCESSIBILITY:
- Full ARIA roles (role="switch", role="tablist", role="tab"), luminous :focus-visible rings, and prefers-reduced-transparency fallbacks.
```

---

## 4. Component-Specific Prompt Snippets

If you are adding a single Liquid Glass component to an existing project, use these focused prompts:

### A. Liquid Glass Buttons
```text
Create a set of iOS Liquid Glass buttons (Primary Pill, Tinted Blue, Destructive Red, and Circular Icon buttons) using HTML, CSS, and vanilla JS.
- Add pointer-tracking radial specular highlights (--mx, --my).
- Add hover lift (`translateY(-2px) scale(1.03)`) and spring press (`scale(0.94)`).
- Attach dynamic SVG `feDisplacementMap` edge refraction for Chromium browsers.
- Do not wrap the buttons in a glass card or box.
```

### B. iOS Switch with Overhanging Glass Knob
```text
Build an iOS-style toggle switch where the track is a matte recessed pill (68x32px, no glass) and the knob is a taller, overhanging Liquid Glass lens (42x42px) that sits over the track edges.
- On :active press, stretch the glass knob horizontally (`scaleX(1.24) scaleY(0.92)`).
- Use `role="switch"`, `aria-checked`, and Space/Enter keyboard support.
- Apply SVG SDF refraction strictly to the glass knob.
```

### C. Segmented Control / Tab Bar with Sliding Glass Overlay
```text
Create an iOS Segmented Control and Floating Bottom Tab Bar.
- Use a dark matte recessed container track (no glass on the outer bar).
- Add a single sliding Liquid Glass lens indicator (`position: absolute`) that smoothly animates `width` and `translateX` to the active tab using `cubic-bezier(0.34, 1.56, 0.64, 1)`.
- Support ArrowLeft and ArrowRight keyboard navigation and recalculate position on window resize.
```

---

## 5. Key Parameters to Mention When Customizing

Include these values in your prompt to fine-tune the optical look:

| Parameter | Recommended Range | Visual Effect |
| :--- | :--- | :--- |
| **Refraction `scale`** | `18` – `35` (Default: `26`) | Controls how strongly background lines bend at the glass edges. |
| **Edge `bezel`** | `12` – `24` (Default: `18`) | Width (in px) of the curved refracting rim around each control. |
| **Base `--glass-bg`** | `rgb(255 255 255 / 0.08–0.15)` | Lower opacity makes SVG refraction more dramatic; higher looks frostier. |
| **Dark Glass `--glass-bg`** | `rgb(14 17 26 / 0.34–0.45)` | Creates a smoked, dark-mode iOS glass aesthetic. |
| **Spring Easing** | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Signature bouncy iOS feel for tab slides, switch knobs, and button presses. |

---

## 6. Troubleshooting Follow-Up Prompts

If the AI's first output misses the mark, send one of these quick correction prompts:

- **AI put glass on the cards/containers:**
  > *"Remove the liquid glass effect and backdrop-filter from all section containers, cards, and wrappers. Keep the layout flat and open, and apply the glass effect strictly to the buttons, switch knobs, and sliding tab overlays."*
- **Refraction looks invisible:**
  > *"Increase the contrast of the background behind the controls (add crisp grid lines or diagonal stripes) and ensure the SVG `feDisplacementMap` scale is at least 26 with `background: rgb(255 255 255 / 0.08)` when refracting."*
- **Switch looks like a normal flat toggle:**
  > *"Make the switch knob taller than the track so it overhangs the top and bottom edges, give it a clear refracting glass surface, and add a horizontal `scaleX(1.24)` stretch on `:active`."*
- **Tab indicator jumps instead of sliding:**
  > *"Replace the per-tab active background with a single absolute-positioned Liquid Glass indicator element that animates its `transform: translateX()` and `width` based on the active tab's `offsetLeft` and `offsetWidth`."*
