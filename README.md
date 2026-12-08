# LeadPilot AI — Landing Page

A single-file, dependency-free landing page for a fictional AI sales-agent SaaS, built as a faithful
reconstruction of a Dribbble concept shot and then extended with a procedural, living background.

### [→ View it live](https://isha-das-06.github.io/leadpilot-ai-landing/)

**One file. No build step. No frameworks. No animation libraries.** Open `index.html` and it runs.

```
index.html   ·   2,342 lines   ·   112 KB   ·   0 dependencies
```

---

## What this is

The page started as a 1:1 replication exercise. The source was not a static image but a 31-second
animated walkthrough, so the reference had to be rebuilt frame by frame — every section, every
spacing decision, every deliberate copy quirk.

Once the static replica matched, it grew a motion layer, and then a reason to move: the product's
own promise is *"an AI sales agent that never sleeps."* So the page does a **day → night cycle**.
Dawn breaks over a wind-blown grass field in the hero. The sky warms toward daylight as you read.
By the closing call to action it is night, and fireflies are out over the same hills.

Nothing about that is a video or a GIF. It is two canvases and about 2,000 procedurally planted
blades of grass.

---

## The living background

### Hero — dawn

A 2D canvas draws four depth-sorted ridge layers. Each ridge is a parametric curve (the sum of two
sines with its own amplitude, frequency and phase), filled with a per-layer vertical gradient that
runs from a pale crest to a deep base. On top of each ridge sit hundreds of grass blades, drawn as
quadratic curves.

| Layer | Blades | Height | Parallax |
|-------|--------|--------|----------|
| Far   | 360    | 4–11px  | 0.030 |
| Mid   | 470    | 6–16px  | 0.058 |
| Near  | 620    | 9–22px  | 0.098 |
| Front | 780    | 13–30px | 0.160 |

**Wind** is three superimposed signals: two slow rolling sines that keep the field breathing, plus a
sharpened travelling gust — `pow(max(0, sin(x·k − t·s)), 4)` — that sweeps left to right and bends
whole stretches at once.

**Clumping.** Blades are not planted uniformly. Two low-frequency waves, seeded differently per
layer, decide where the grass grows thick, so the field has tufts and thin patches instead of the
even stubble of a random scatter. The waves are floored at 0.42 so no stretch ever goes bald.

**Cursor.** Move the pointer over the hero and the grass parts around it. Every blade inside a 180px
radius takes a push along the vector away from the cursor, falling off quadratically with distance.

**Depth.** Scroll offset and a smoothed mouse offset are both scaled by each layer's parallax factor,
so the near grass tracks you five times harder than the horizon. Aerial perspective does the rest.

### Content — daylight

The hero's sky is driven by four CSS custom properties. As you scroll past the hero, JavaScript
interpolates each one from the dawn palette toward the daytime palette:

```
dawn  #dfe7ec → #ece6dc → #f7efe1 → #fbf3e6
day   #c6dbee → #dde8e4 → #edf1e8 → #f3f3ec
```

The radial gradient that paints the sky never changes — only its stops do.

### Closing CTA — night

A second canvas, same engine, different mood: two near-black silhouette ridges, a drifting star
field, a green horizon glow, and fireflies on independent wander paths, each with its own blink
period and a soft radial halo.

### Making it fast

~2,000 blades at 60fps, on canvas, without breaking a sweat:

- Blades are bucketed into three shade groups per layer, so the whole field is **12 `stroke()` calls**
  per frame rather than 2,000.
- One shared `requestAnimationFrame` drives both canvases.
- An `IntersectionObserver` pauses each canvas the moment it leaves the viewport.
- `devicePixelRatio` is capped at 2.
- A `ResizeObserver` watches the hero, which grows as its contents reveal.
- `prefers-reduced-motion: reduce` disables the field entirely and falls back to static CSS hills.

---

## The motion layer

Everything else that moves is CSS, orchestrated by one `IntersectionObserver`.

**Headline split.** The hero headline is split on its `<br>` tags into line spans — inner markup
preserved — and each line rises from `translateY(.4em)` with a 7px blur dissolving to zero. The
green highlight box behind "Agent" then wipes in with `scaleX`.

**Donut chart.** An `@property`-registered `--p` number animates 0 → 100, driving a `conic-gradient`
mask that sweeps the ring into existence. The percentage label sits on a higher layer so the mask
never touches it.

**Bars.** `transform-origin: bottom` plus `scaleY(0 → 1)`, staggered 55ms apart via `--i`.

**Counters.** Numbers count up on reveal. The formatter does a round-trip check — if re-formatting
the target does not reproduce the original string, the original is restored verbatim. This exists so
the shot's intentional `$5,00` survives being counted to.

**FAQ.** Real height animation with `grid-template-rows: 0fr → 1fr`. No max-height guessing.

**Sticky nav.** A full-bleed `100vw` `::before` pseudo-element fades in a blurred backdrop on scroll,
so the nav can gain a background without its content losing its max-width centering.

**Grain.** A fixed `feTurbulence` SVG data-URI at 3.8% opacity in `overlay` blend mode, over the
whole page.

**Agent terminal.** The AI panels type out a rotating set of status lines behind a blinking caret.

---

## Everything is hand-built

There are no images in this project. Not one.

- Card artwork, the floral band, the gradient orb, FAQ thumbnails, the logo mark — **pure CSS**.
- The landscape — **canvas 2D, drawn from math**.
- The only external request is the webfont.

```
General Sans  (Fontshare)  →  Figtree  →  system stack
```

Type is set light throughout: display sizes at weight 300, body at 400, nothing above 500.

---

## Running it

```bash
git clone https://github.com/Isha-Das-06/leadpilot-ai-landing.git
cd leadpilot-ai-landing
start index.html        # Windows
open  index.html        # macOS
```

There is no `npm install`. There is no dev server. It is a file.

---

## Structure

```
index.html
├── <style>            design tokens, layout, all 11 sections
├── <style id="motion">reveal system, chart animations, nav, FAQ
├── <style id="scene"> sky variables, canvas placement, grain
├── <body>
│   ├── hero           canvas field + headline + dashboard mockup
│   ├── achievement    big statement + stat band
│   ├── features       draggable card rail
│   ├── steps          four-step process
│   ├── replace        cost-comparison stack
│   ├── command        AI command center
│   ├── testimonials
│   ├── pricing        monthly / yearly toggle
│   ├── faq            accordion
│   ├── cta            night canvas + fireflies
│   └── footer
├── <script>           motion layer
└── <script>           field engine (hero + night)
```

---

## Notes

- Copy quirks from the original concept (`Start Free Trail`, `$5,00`, `forecasing`) are preserved
  deliberately — this is a replication, and they are part of the reference.
- Avatar images point at a placeholder service and will not load offline. Everything else will.
- Tested in Chromium. `@property` and `backdrop-filter` are the two features with the narrowest
  support; both degrade without breaking layout.

## Credit

Visual design based on the *AI Sales Agent SaaS Landing Page* concept shot on Dribbble. This is a
front-end reconstruction built as a craft exercise — all code written from scratch. Credit for the
original design direction belongs to its author.

## License

MIT — see [LICENSE](LICENSE).
