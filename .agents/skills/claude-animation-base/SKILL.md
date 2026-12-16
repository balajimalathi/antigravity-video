---
name: claude-animation-base
description: >-
  Build hand-painted 2D cartoon animations and character shorts using p5.js and p5.brush with the ClaudeAnimationBase starter kit (Clawd character, 31 acted emotions, watercolor/boiling linework, browser studio preview, diagnostic contact sheets, and headless Chrome + FFmpeg MP4 rendering). Use when creating hand-drawn/watercolor code-driven 2D character animations or working with ClaudeAnimationBase.
---

# Claude Animation Base (`p5.js` + `p5.brush`)

A starter kit and animation engine for hand-painted, frame-deterministic 2D cartoon shorts starring **Clawd** (or custom painted characters).

## Required First Step

Read [ANIMATION_GUIDE.md](ANIMATION_GUIDE.md) in full before writing any scene code. It defines the seven core rules (handmade brush/wash look with boiling linework, flat 2D only, no text, an event in every scene, viewer-paced reads, transitions at every seam, unified piece), classic character animation principles, and the complete engine API.

Also inspect the model sheets before drawing:
- [docs/emotions.jpg](docs/emotions.jpg) (animated preview: [docs/emotions.webp](docs/emotions.webp)) — all 31 acted emotions.
- [docs/views.jpg](docs/views.jpg) — five key views, motion helpers, and hats.

## Directory Layout

| Path | Purpose |
|---|---|
| `ANIMATION_GUIDE.md` | Rules, storyboard format, review loop, and full engine API |
| `src/config.js` | `PROJECT = { duration, bpm, offset, audio? }` |
| `src/core.js` | Canvas (`1920x1080`), palette (`PAL`), timing/motion helpers, `paint()`, camera, `glow()`, paper grain, render hooks |
| `src/clawd.js` | Clawd character: views, `emotions()`, eyes, mouths, hats, emotes, moves (`jump()`, `turn()`, `spinView()`, `feel()`) |
| `src/timeline.js` | `shots()`, `LOOPS`, `brushWipe()` |
| `src/sheets.js` | Model sheet loops (`?loop=emotions`, `?loop=views`) |
| `src/scenes/demo.js` | 11-second reference example |
| `studio.html` | Interactive browser scrubber (`?t=2.5` or `?loop=emotions`) |
| `render.mjs` | Headless Chromium (Puppeteer) + FFmpeg renderer for sheets, strips, crops, stills, and MP4s |
| `gpu_probe.mjs` | Probes Chrome/ANGLE WebGL renderer flags on headless Linux/GPU nodes |

## Prerequisites & Setup

Requires **Node.js**, **Google Chrome** (or Playwright Chromium via `--chrome=<path>` / `CHROME_PATH`), and **FFmpeg** on `PATH`.

```bash
npm install
```

> **Performance note:** `p5.brush` watercolour fills run on WebGL and can take seconds per frame on integrated graphics or `--soft-gl` software rendering. For fast previews or CPU-only machines, swap watercolour fills for lighter washes/strokes while developing.

## Workflow

1. **Storyboard first:** Write `STORYBOARD.md` with logline, world/palette arc, motif, Clawd's emotion arc, and per-shot `reads` with explicit start–end timings and transitions.
2. **Build shot-by-shot:** Configure `PROJECT` in `src/config.js`, create a scene IIFE in `src/scenes/<name>.js` ending in `shots([...])`, and point `studio.html` at your scene script. Keep every frame a **pure function of `(t, lt, dur)`** (no mutable cross-frame state or `Math.random()`; use `hash(i)` and `boilSeed(key)`).
3. **Visual review loop:** Render contact sheets, frame strips, and crops to inspect poses, reads, boil stability, contacts, and transitions:
   ```bash
   node render.mjs --sheet=0.1,0.8,1.6,2.4,3.1,3.9 --cols=6 --w=320 --out=out/check/sheet.jpg
   node render.mjs --strip=2.1:2.6 --cols=6 --w=320 --out=out/check/strip.jpg
   node render.mjs --sheet=2.3,2.4 --crop=760,420,500,400 --w=500 --out=out/check/face.jpg
   ```
4. **Render final MP4:**
   ```bash
   node render.mjs --clip --out=out/video.mp4
   # Or parallel/resumable frame render + encode:
   node render.mjs --frames --workers=4
   node render.mjs --encode --out=out/video.mp4
   ```
