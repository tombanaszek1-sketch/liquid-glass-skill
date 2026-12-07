# Liquid Glass components

Markup for every component the renderer supports. Each snippet lives inside a `data-glass-stage` (except SVG glass and solids). Sizes, radii and layout come from your own CSS; the renderer reads the box and `border-radius` of each element. Classes like `.card` or `.pill` are yours; only the `lg-` classes and `data-` attributes are part of the system.

## Contents
1. Stage and backdrops
2. Panels: card, buttons, icon buttons
3. Lens group: tab bar, segmented control, backdrop switcher
4. Slider and toggle
5. Inputs and forms
6. Split compare with divider
7. Tiles: gallery of frames
8. 3D blob over the UI
9. Ray-traced solid, 9b. Thick glass inside a stage
10. SVG glass for fixed elements
11. JS API

---

## 1. Stage and backdrops

```html
<section data-glass-stage data-backdrop="silk">…</section>
<section data-glass-stage data-src="/img/hero.jpg">…</section>               <!-- photo, cover fit -->
<section data-glass-stage>
  <video data-glass-backdrop src="/loop.mp4" autoplay muted loop playsinline></video>   <!-- hidden, painted by the shader -->
  …
</section>
```

Built-in backdrops: `silk` (green satin), `gold` (amber satin), `type` (GLASS / REFRACT rows, glowing centre row), `bokeh`, `ember` (orange stripes), `blue` (blue stripes), `pool` (water caustics), `city` (night skyline), `map` (street map), `sunset` (sea at dusk, good "video"), `code` (editor), `grid` (checkerboard, harsh but shows refraction best). Give the stage a height (`min-height: 100svh` or similar).

## 2. Panels

```html
<article class="card" data-glass="panel" data-refract="44" data-bezel="40">…</article>          <!-- border-radius: 28px -->

<button class="pill" data-glass="panel" data-refract="22" data-bezel="20">Clear</button>
<button class="pill" data-glass="panel" data-refract="22" data-bezel="20" data-frost="2.6">Frost</button>
<button class="pill" data-glass="panel" data-refract="22" data-bezel="20" data-tint="255,104,46,.45">Tinted</button>
<button class="pill" data-glass="panel" data-refract="40" data-bezel="23">Thick</button>
<button class="pill" data-glass="panel" data-refract="8" data-bezel="7">Thin</button>

<!-- round icon toggle: aria-pressed + data-on tint while pressed -->
<button class="round" data-glass="panel" data-refract="34" data-bezel="34"
        aria-pressed="false" data-on="40,120,255,.8" aria-label="Wi-Fi"><svg>…</svg></button>
```

Pills need `border-radius: 999px`, round buttons `50%`. Give text on bright backdrops a dark tint: `data-tint="8,10,8,.22"`.

## 3. Lens group

The active option is marked by a glass lens that slides, swells and can be dragged to another option.

```html
<nav class="tabbar" data-glass="panel" data-refract="34" data-bezel="28" data-lens-group aria-label="Main">
  <span data-glass="lens" data-refract="12" data-bezel="16" data-tint="255,255,255,.08"></span>
  <button class="on" aria-pressed="true">Home</button>
  <button aria-pressed="false">Energy</button>
  <button aria-pressed="false">Settings</button>
</nav>
```

- Backdrop switcher: give the buttons `data-backdrop="pool"` etc.; `initLiquidGlass` switches the stage.
- View switcher: add `data-mode-group` to the group and `data-mode="glass|split|blur"` to the buttons.
- Any other reaction: listen for the bubbling `lg:pick` event (`e.detail` is the button).
- The lens needs vertical insets from CSS (`top`/`bottom`, default 4px); `left`/`width` are set by JS.
- A lens group without a panel behind it (for example inside a card) can use `data-fill="255,255,255,.14"` on the group as its track.

## 4. Slider and toggle

```html
<div class="lg-slider" style="--v:80">
  <span class="track" data-fill="255,255,255,.28"></span>
  <span class="fill" data-fill="255,104,46,1"></span>
  <span class="thumb" data-glass="lens" data-refract="12" data-bezel="13" data-mag="1.35"></span>
  <input type="range" min="0" max="100" value="80" aria-label="Brightness">
</div>
<span data-slider-out="%">80%</span>   <!-- optional live value, sibling of the slider -->

<button class="lg-toggle on" role="switch" aria-checked="true" aria-label="Focus"
        data-fill="255,104,46,1" data-on="255,104,46,1" data-off="255,255,255,.22">
  <span class="lg-knob" data-glass="lens" data-refract="12" data-bezel="13" data-mag="1.2"></span>
</button>
```

The knob can be clicked or dragged; the track colour blends while dragging and release decides on/off.

Vertical slider (control-center style): a panel with a `data-fill` child whose height is `calc(var(--v) * 1%)`, `role="slider"`, pointer handler that maps the y position to `--v`. See `.vs` in the reference site.

## 5. Inputs and forms

```html
<form class="signin" data-glass="panel" data-refract="40" data-bezel="32" data-tint="24,8,0,.32">
  <label class="field" data-fill="0,0,0,.3"><input type="email" placeholder="Email" aria-label="Email"></label>
  <button data-glass="lens" data-refract="10" data-bezel="18" data-tint="255,104,46,.65">Sign in</button>
</form>
```

Input wells are `data-fill` (pill shaped); buttons on a panel are lenses so they refract the panel.

## 6. Split compare

```html
<section data-glass-stage data-backdrop="silk" data-split>
  <div data-divider>
    <span class="chip">CSS BLUR</span><span class="chip">REAL GLASS</span>
    <button class="knob" data-glass="lens" data-refract="20" data-bezel="22" data-mag=".75" aria-label="Move the line"></button>
  </div>
  <div data-anchor>…the UI being compared…</div>
</section>
```

The line sweeps on its own until dragged (or moved with arrow keys on the knob). `data-split="0.03"` pins it. Left of the line every glass element renders as CSS-style blur with a 1 px light border.

## 7. Tiles

Several frames, each with its own backdrop, from one canvas (max 8 per stage):

```html
<section data-glass-stage>
  <div class="grid">
    <div class="tile" data-tile="pool">…glass inside…</div>
    <div class="tile" data-tile="gold">…</div>
  </div>
</section>
```

Tiles take the `border-radius` of the first tile. Change `el.dataset.tile` at runtime to swap a frame's backdrop (lock-screen wallpaper cycling).

## 8. 3D blob over the UI

```html
<section data-glass-stage data-backdrop="type">
  <div data-anchor>…dashboard…</div>
  <div data-blob role="img" aria-label="Glass blob, draggable"></div>
</section>
```

The blob inverts what lies behind it, wobbles, has a rainbow rim, drifts around `[data-anchor]` until dragged. It is copied above the HTML by an overlay canvas, so HTML under it is covered (not refracted).

## 9. Ray-traced solid

```html
<section data-glass-solid data-shape="sphere">  <!-- sphere | pill | blob; data-scene="studio|type" -->
  <div data-divider></div>                        <!-- optional: CSS-blur disc on the left -->
  <h2>Real 3D glass.</h2>
</section>
```

Drag to rotate. Change `solid.shape` (0 sphere, 1 pill, 2 blob) at runtime for a shape picker.

## 9b. Thick glass inside a stage

A piece of glass you look through, drawn by the stage shader on top of panels and lenses. Shape from the element's box and `border-radius`, like every other glass.

```html
<section data-glass-stage data-src="/img/poster.jpg">
  <div class="chip" data-glass="thick" data-tilt="24" aria-hidden="true"></div>              <!-- border-radius: 999px -->
  <div class="badge" data-glass="thick" data-mag="1.15" data-ripple="off"></div>               <!-- calmer: less magnification, no ripple -->
  <div class="hero-pill" data-glass="thick" data-rx="18" data-ry="-12"></div>                  <!-- fixed tilt -->
</section>
```

Leave `data-refract` (thickness) and `data-bezel` (rim) out to get the tuned defaults; they scale with the element. Behind it put something with detail: text, lines, a dot grid or a photo. The interior magnifies, the rim shows a mirrored band and bright lines fan into rainbows; over a flat colour none of that is visible.

Scripted motion: set `el.dataset.rx` / `el.dataset.ry` every frame (degrees) for an auto tilt, and `stage.tap(el, clientX, clientY)` for a ripple without a press. Do not put CSS 3D transforms on the element itself.

## 10. SVG glass for fixed elements

```html
<div style="position:fixed;top:14px;left:0;right:0;display:flex;justify-content:center;pointer-events:none;z-index:50">
  <nav class="jump" data-svg-glass data-refract="16" data-lens-group style="pointer-events:auto;border-radius:999px;padding:5px">
    <span class="jump-lens" data-glass="lens"></span>
    <button class="on" aria-pressed="true" data-to="#top">Top</button>
    <button aria-pressed="false" data-to="#examples">Examples</button>
  </nav>
</div>
<script type="module">
  import { initLiquidGlass, lensGroups } from './liquid-glass.js';
  await initLiquidGlass();
  lensGroups(document.querySelector('.jump').parentElement,
    (g, btn) => document.querySelector(btn.dataset.to).scrollIntoView({ behavior: 'smooth' }));
</script>
```

The lens here is plain CSS (give `.jump-lens` a light background and inset highlight; it is outside any stage). Chromium refracts whatever scrolls beneath, text included; other browsers get blur.

## 11. JS API

```js
import { initLiquidGlass, svgGlass, lensGroups, KIND } from './liquid-glass.js';
const { stages, solids } = await initLiquidGlass();

stages[0].params.refract = 2.4;   // global multipliers: refract, bezel, disp, frost, spec, shadow, tint
stages[0].kind = KIND.pool;       // switch backdrop
stages[0].mode = 'split';         // glass | split | blur
stages[0].onTick = (t) => { … };  // per-frame hook (seconds), e.g. drive an auto demo
stages[0].tap(el, x, y);          // ripple a data-glass="thick" element from a client point
solids[0].shape = 2;              // morph into the blob
```
