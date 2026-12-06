---
name: liquid-glass
description: Liquid Glass for websites - real refracting glass, not blur. A WebGL2 renderer turns any HTML element into thick glass that bends the backdrop at its rim, splits colour (dispersion), catches a soft rim light, magnifies like a lens and can be dragged; plus an SVG backdrop-filter variant for fixed bars over HTML and ray-traced 3D glass (sphere, pill, morphing blob). Use whenever the user wants "Liquid Glass", "like Apple Liquid Glass / iOS 26", "real glass", "glass that bends light", refraction, glass buttons, tab bars, cards, toggles or sliders that look like real glass, a CSS-blur vs real-glass comparison, or 3D glass objects on a page - in any language, and even if they only say "glass effect" but mean the Apple look. Wins over glassmorphism-depth whenever refraction is wanted; plain frosted blur stays with glassmorphism-depth.
---

# Liquid Glass

Real glass bends light; CSS `backdrop-filter: blur()` only averages pixels. This skill ships a tested renderer that does the bending. Source of truth is `assets/liquid-glass.js` (renderer, ~1300 lines, no dependencies) and `assets/liquid-glass.css` (layering + component CSS). Copy both into the project; do not rewrite the shaders from memory, they carry fixes for artefacts that are easy to reintroduce.

Copy-paste markup for every component (cards, buttons, tab bars, sliders, toggles, split compare, 3D glass, SVG nav): `references/components.md`.

## Pick the technique

| Situation | Use | Why |
|---|---|---|
| Hero, section or card area with its own backdrop (pattern, photo, video) | **WebGL stage** `data-glass-stage` | Full control: refraction, dispersion, lenses, split compare, works in every WebGL2 browser |
| Element that floats above everything (fixed nav, toolbar, dock over normal HTML) | **SVG glass** `data-svg-glass` | It sits above all canvases; the SVG displacement filter refracts the real HTML beneath it, text included. Chromium only, others fall back to blur |
| Showcase object, "3D glass", glass sphere or pill | **Solid** `data-glass-solid` | Ray traced: total internal reflection, the image flips like a real sphere |
| Only a frosted panel is wanted | not this skill | Use glassmorphism-depth |

Glass needs something to bend. Over a flat colour, refraction is invisible and the result looks like a cheap blur. If the page has no detailed backdrop, give the stage one (built-in `silk`, `gold`, `type`, `bokeh`, `ember`, `blue`, `pool`, `city`, `map`, `sunset`, `code`, `grid`) or a photo or video, and say so to the user.

## Quick start

1. Copy `assets/liquid-glass.js` and `assets/liquid-glass.css` into the project (static: next to `index.html`; Next.js: `public/`).
2. Markup:

```html
<link rel="stylesheet" href="liquid-glass.css">

<section data-glass-stage data-backdrop="silk">        <!-- or data-src="hero.jpg" / <video data-glass-backdrop> inside -->
  <h1>Headline</h1>
  <article class="card" data-glass="panel" data-refract="44" data-bezel="40" style="border-radius:28px">…</article>
  <button data-glass="panel" data-refract="22" data-bezel="20" style="border-radius:999px">Clear</button>
</section>

<script type="module">
  import { initLiquidGlass } from './liquid-glass.js';
  const { stages } = await initLiquidGlass();
</script>
```

   The module import does not run from `file://` (double-click). Serve the folder (`python -m http.server`) and tell the user so in the hand-off.

3. Next.js / React: render the markup normally, then in a client component `useEffect(() => { import(/* webpackIgnore: true */ '/liquid-glass.js').then((m) => m.initLiquidGlass()); }, [])`. The renderer reads positions, sizes, radii and attributes every frame, so React state changes (moving lenses, toggles, new elements) need no extra calls. Calling init again is safe (StrictMode double effects, route changes): stages that exist are kept, new `[data-glass-stage]` elements are picked up, stages whose element left the DOM free their WebGL context.

The shape of the glass is the element's own box and `border-radius`; the glass itself is painted by the canvas behind the content, so `[data-glass]` elements must have a transparent background (the CSS does that).

## Attribute API

| Attribute | On | Meaning |
|---|---|---|
| `data-glass-stage` | section | One WebGL canvas behind this element. Glass only renders inside a stage |
| `data-backdrop` | stage, or a button in a lens group | Backdrop by name (see list above) or `image` |
| `data-src` / child `[data-glass-backdrop]` | stage | Photo (`img`), `video` or `canvas` painted with object-fit cover. Same origin or CORS, otherwise WebGL refuses the pixels |
| `data-glass="panel"` | any element | Glass that refracts the backdrop outward like a thick convex slab |
| `data-glass="lens"` | small element on top of panels | Magnifier: refracts inward and also sees panels and `data-fill` shapes. Use for slider thumbs, toggle knobs, active tab pills, menu highlights |
| `data-refract` | glass | Bend strength in CSS px (how far the rim pulls in the surroundings) |
| `data-bezel` | glass | Width of the curved rim in CSS px, capped at half the short side. Round buttons: bezel = radius gives a full dome |
| `data-frost` | panel | Extra blur inside the glass (mip level, 0 to 4) |
| `data-mag` | lens | Magnification, `1.2` to `1.5` typical, `<1` shrinks (glass marble knob) |
| `data-tint` | glass | `"r,g,b,a"` colour mixed into the glass; dark tints keep text readable on bright backdrops |
| `data-fill` | element | Flat shape `"r,g,b,a"` drawn into the scene so lenses can refract it (slider tracks, toggle tracks, input wells). Pill shaped |
| `data-split` / `data-mode="glass\|split\|blur"` | stage | Split compare: CSS-style blur left of the line, real glass right. Needs a `data-divider` child |
| `data-divider` (+ `.knob` lens) | inside stage | Draggable line; auto-sweeps until touched. The line spans the full stage height; `data-anchor` on the subject centres the sweep on it and puts the knob just above it |
| `data-lens-group` | flex row of buttons + one lens | Tab bar / segmented control: the lens slides to the clicked option and can be grabbed and dragged; snaps on release. `button.on` marks the active one. `data-mode-group` makes its `data-mode` buttons switch the stage mode |
| `data-tile="kind"` | elements inside a stage | Gallery of frames, each with its own backdrop, from one canvas (max 8) |
| `data-blob` | inside stage | 3D glass ball over the UI, draggable, drifts until touched |
| `data-glass-solid` + `data-shape="sphere\|pill\|blob"` + `data-scene="studio\|type"` | section | Ray-traced 3D glass; with a `data-divider` child it is split against a CSS-blur disc |
| `data-svg-glass` (+ `data-refract`) | fixed element | SVG displacement backdrop filter |

JS handles for live tuning: `stage.params = { refract, bezel, disp, frost, spec, shadow, tint }` (global multipliers, defaults `1.8, 1.5, .14, 0, 1, .3, 1`), `stage.kind`, `stage.mode`, `stage.split`; `lensGroups(root, onPick)` for groups outside a stage; `svgGlass(el, { refract })`.

## Presets that look right

Values are CSS px at default global params, tuned side by side against reference footage of the iOS 26 look.

| Component | refract / bezel | Other |
|---|---|---|
| Card, widget, sheet (~300 px) | 36-46 / 30-42 | `data-tint="8,10,8,.22"` on bright backdrops |
| Pill button | 22 / 20 | Frost variant `data-frost="2.6"`, tinted `data-tint="255,104,46,.45"` |
| Thick / thin pill | 40 / 23 · 8 / 7 | |
| Round icon button (60-80 px) | 32-34 / 32-34 | pressed state via `aria-pressed` + `data-on="r,g,b,a"` |
| Nav bar / tab bar | 26-34 / 22-28 | lens inside: 10-12 / 12-16, `data-tint="255,255,255,.08"` |
| Slider thumb (lens, 28 px) | 12 / 13 | `data-mag="1.35"`, track and fill as `data-fill` |
| Toggle knob (lens) | 12 / 13 | `data-mag="1.2"`, the toggle button itself is the `data-fill` track |
| Divider knob (glass marble) | 20 / 22 | `data-mag=".75"` |
| Alert / menu (text heavy) | 30-34 / 24-28 | `data-frost="1.6-2.6"` and `data-tint="12,14,24,.4"` for legibility |
| Hero card on stripes (contours effect) | 74 / 104 | bezel near half the short side bends the whole interior |

## Why it looks real (keep these when changing anything)

- **Panels pull the surroundings in.** The rim samples outward along the normal, so the backdrop around the panel appears squeezed into its edge. That, not blur, is what reads as thick glass.
- **Lenses push inward.** A lens sitting on a panel must not pull in what lies outside it, or it shows the panel's rim as a second outline (looks like a bug). Inward + capped at 55% of its half size.
- **Smooth normal field.** The exact SDF of a rounded rectangle jumps direction on the corner diagonals and the glass shows hard creases. The renderer uses a soft-min of the two edge distances (`K = .42 * radius`). Pills and circles keep the exact SDF.
- **No hard outline.** Real glass has a soft specular rim, strongest top left, weaker bottom right. A crisp 1 px white border is the CSS-blur look; it belongs only on the blur side of a comparison.
- **Dispersion grows toward the rim** and stays subtle (`disp .14`). Neon rainbow lines everywhere look fake.
- **The rim darkens a little**, more on the bottom edge, so panels read as volume.
- **Motion springs.** Lenses slide with an overshooting curve and swell (scale 1.14 x 1.32, mag 1.25) while grabbed, then settle.

## Limits and traps

- **HTML is not refracted by WebGL glass.** The canvas only sees its backdrop, other glass and `data-fill` shapes. Text and icons sit crisp on top, which is fine; things that must bend (tracks, colour fills) become `data-fill`. For glass over arbitrary HTML use `data-svg-glass`.
- **`overflow: hidden` does not clip glass**; the shader reads the element's rectangle. Keep glass inside its stage and animate size (height, width) instead of sliding it out of view.
- **Budget per stage:** 24 panels, 12 lenses, 16 fills, 8 tiles. Extra elements are silently skipped. Long lists (chat) must recycle; galleries use tiles.
- **WebGL contexts:** browsers allow about 16. One stage per screen-sized section is fine; for a grid of small demos use one stage with `data-tile` frames.
- **Nested panels** do not refract each other; controls on a panel should be lenses.
- **The class `.dragging` on a `[data-glass]` element scales it.** Use another class (for example `.held`) for other drag gestures.
- **SVG glass** only renders in Chromium; Safari and Firefox get `.lg-css-glass` blur. Say this to the user.
- **Contrast:** check text on glass against the brightest part of the backdrop; add a dark `data-tint` or frost rather than a text shadow alone.
- **Failure modes are handled, not hidden:** no WebGL2, a shader that fails to compile or a lost context switch the stage to the `.no-gl` CSS blur (a restored context rebuilds it); a cross-origin photo without CORS is dropped with a console warning and the stage falls back to `silk`. Check the console for `[liquid-glass]` lines.
- **Performance:** canvases render only while visible, pixel ratio is capped at 1.75, `prefers-reduced-motion` freezes backdrop motion and auto animations.

## Workflow

1. Pick the technique from the table and the backdrop. If the user has a reference (reel, screenshot), study it frame by frame first: how far the rim bends, rim light, tint, which elements are lenses.
2. Copy the assets, build the markup from `references/components.md`, start from the presets.
3. Run it in a real browser. Zoom screenshots on rims and corners at 390, 768 and 1440 px: no creases on corner diagonals, no double outlines on lenses, refraction visible on the chosen backdrop, text readable, no console errors.
4. When comparing against a reference, a split view (`data-split`) is the fastest way to show the difference.
5. Tell the user the limits that apply to their build (HTML not refracted under WebGL glass, SVG glass Chromium only).
