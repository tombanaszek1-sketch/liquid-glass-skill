<div align="center">

# Liquid Glass

**A skill for Claude Code and other coding agents that builds real refracting glass for the web.**

Not `backdrop-filter: blur()`. Glass that bends what is behind it, the way Apple's Liquid Glass does.

[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-d97757)](#install)
[![WebGL2](https://img.shields.io/badge/WebGL2-no%20dependencies-2b2b2b)](#what-the-skill-contains)

![CSS blur on the left, Liquid Glass on the right, the divider sweeping across a card and two buttons](docs/images/compare-sweep.gif)

</div>

## Blur is not glass

Left of the line is the standard CSS frosted look. Right of the line is the same card rendered by this skill. Blur averages the pixels behind it. Thick glass pulls the backdrop in at its rim, splits the colours a little and magnifies what sits under it.

![Close-up: the blurred half smears the stripes, the glass half bends them around the rounded corner](docs/images/compare-rim-closeup.jpg)

| | |
|---|---|
| ![Glass card and buttons over coloured stripes, split down the middle](docs/images/compare-card.jpg) | ![Slider and toggle on a glass card over green silk, split down the middle](docs/images/compare-controls.jpg) |
| Card and buttons. The stripes bend at every rim on the right. | Slider and toggle. The thumbs are lenses that magnify the track. |

![A 3D glass sphere: flat frosted disc on the left, ray-traced sphere with refraction and dispersion on the right](docs/images/compare-3d.jpg)

Ray-traced 3D glass. On the left, a CSS-blur disc. On the right, a sphere with refraction, dispersion and total internal reflection.

### Thick glass: four tests

![Four rows: text, a bright line, a tilted pill and a tapped pill, each shown with CSS blur, panel glass and thick glass](docs/images/compare-thick.jpg)

`data-glass="thick"` traces each pixel's ray through a real slab of glass: in through a curved top face, out through a flat bottom face, one index of refraction per colour channel. Top to bottom:

1. **Text.** Blur smears it. Thick glass magnifies it and mirrors it at the rim.
2. **A bright line.** Blur dims it. Thick glass moves it toward the rim and fans it into a rainbow.
3. **Tilt.** The pill leans toward the pointer in real 3D, and what you see through it shifts.
4. **Tap.** A ring of waves runs out from the tap and the outline wobbles like jelly, then settles.

## Install

### Claude Code

```
/plugin marketplace add tombanaszek1-sketch/liquid-glass-skill
/plugin install liquid-glass@liquid-glass
```

Or download [`liquid-glass.zip`](https://github.com/tombanaszek1-sketch/liquid-glass-skill/releases/latest/download/liquid-glass.zip) and unpack it into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

### Claude apps

Download [`liquid-glass.zip`](https://github.com/tombanaszek1-sketch/liquid-glass-skill/releases/latest/download/liquid-glass.zip) and upload it as a custom skill in the app's settings.

### Other agents (Codex, Cursor, Gemini CLI, Copilot and others)

The skill is a plain folder of Markdown, JavaScript and CSS, so it works with any agent that can read files. Copy `skills/liquid-glass` into your project and add one line to your `AGENTS.md` (or the agent's rules file):

```
For glass, Liquid Glass or refraction effects, follow skills/liquid-glass/SKILL.md.
```

If your agent supports skill folders natively, drop `skills/liquid-glass` into its skills directory instead.

## Use it

Ask for glass the way you normally would:

> Add a Liquid Glass nav bar and a glass card with our opening hours over the hero.

> I want a tab bar like iOS 26 where you can drag the glass bubble between tabs.

> Show my client CSS blur next to real glass, with a line they can drag.

The agent picks the right technique, copies the renderer into your project and uses presets that are already tuned, so it does not have to guess at shaders.

## What the skill contains

```
skills/liquid-glass/
  SKILL.md                    when to use which technique, presets, pitfalls
  assets/liquid-glass.js      WebGL2 renderer, ES module, no dependencies
  assets/liquid-glass.css     layering and component styles
  references/components.md    copy-paste markup for every component
```

The renderer turns any element with a `data-glass` attribute into glass. The shape comes from the element's own box and `border-radius`, so layout stays in your HTML and CSS.

- Glass panels, cards, pill buttons and round buttons
- Tab bars and segmented controls with a lens you can drag that snaps into place
- Sliders and toggles whose thumbs magnify the track
- A split view (blur left, glass right) for showing the difference
- SVG glass for bars fixed above the whole page. It refracts the real HTML underneath, text included
- Thick glass objects that magnify, mirror at the rim, tilt toward the pointer and ripple when tapped
- Ray-traced 3D glass: sphere, pill or morphing blob
- Twelve animated backdrops, or your own photo, video or canvas

It also handles the failure cases: no WebGL2, a lost GPU context, a cross-origin photo without CORS. In each case the page falls back to CSS blur instead of breaking, and recovers when it can.

## Does it help?

I gave the same model three prompts (a landing page, a draggable tab bar, a blur-vs-glass comparison), once with the skill and once without, and checked the results in a real browser.

| | With skill | Without skill |
|---|---|---|
| Checks passed | 19 of 19 | 17 of 19 |

Without the skill, two of the three results looked like ordinary frosted blur, because the rims did not visibly bend anything. Three prompts are a small sample, so treat this as a sanity check rather than a benchmark.

## Browser support

The WebGL glass works in every browser with WebGL2: current Chrome, Edge, Firefox and Safari. The SVG glass for fixed bars renders only in Chromium-based browsers; Safari and Firefox get a CSS blur instead.

## Limits

- WebGL glass refracts its backdrop, other glass and flat `data-fill` shapes, but not the HTML text on top of it. Text stays sharp, which is usually what you want. For glass over arbitrary HTML, the skill uses the SVG variant.
- Each stage handles up to 24 panels, 12 lenses, 16 fills, 8 tiles and 6 thick glass objects. Browsers allow about 16 WebGL contexts per page, so one stage per screen-sized section works best.
- Photos from another domain need CORS headers.

## License

MIT. Use it in client work, products and anything else.

"Liquid Glass" is Apple's name for its design language. This project is not affiliated with or endorsed by Apple.
