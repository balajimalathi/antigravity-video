# Kaz Studio Free

11 code-driven video styles for Claude. Every frame is drawn in code (canvas, three.js or cairo) and rendered to MP4, with no AI image or video generators, so characters and text stay consistent.

## What's inside
- `kaz-studio-free.plugin`: the plugin to install
- `Demo Clips/`: an 8-second sample of each style that has one
- `README.md`: this guide

## Install
1. Open Claude (desktop app or claude.ai).
2. Drag `kaz-studio-free.plugin` into a chat, or upload it under your plugins/skills settings.
3. Press **Install** on the plugin card.
4. Ask for a video in one of the styles below, or type its slash command (for example `/dan-koe`).

## Requirements
- Node.js 18+, Python 3.9+, ffmpeg, Google Chrome or Chromium
- The first time you use a style, it installs its own packages (and, for voiced styles, about 1 GB of free voice models). Later runs skip this step.

## The 11 styles

| # | Style | Skill / command | Voice | Demo clip |
|---|---|---|---|---|
| 1 | Dan Koe minimal line art: one dot grows into a branching tree, one quiet lowercase line | `/dan-koe` | No | dan-koe.mp4 |
| 2 | Stick-figure explainer: bright cartoon world, stick people, whip cuts, 1–2 word captions | `/stick-figure` | Yes | stick-figure.mp4 |
| 3 | Kurzgesagt-style space shot: flat planets to scale, label tags, one caption | `/kurzgesagt` | No | kurzgesagt.mp4 |
| 4 | Low-poly PS1-style 3D scene: chunky pixels, dithering, small yellow captions | `/low-poly` | No | low-poly.mp4 |
| 5 | 3D map route: white city, route draws itself, pin drop, ETA card | `/map-route` | No | map-route.mp4 |
| 6 | GrowKaz Stickman: cinematic stick figures, moody sets, close-ups, full pipeline with music and SFX | `/make-2d-video` | Yes | growkaz-stickman.mp4 |
| 7 | 3D Kaz: low-poly 3D explainer with HUD counters and serif captions | `/make-3d-video` | Yes | 3d-kaz.mp4 |
| 8 | 2D Motion: flat cartoon cast, school and home sets, speech bubbles | `/make-video` | Optional | 2d-motion.mp4 |
| 9 | Detailed Animation2: lore and biography videos in a detailed cel-vector style | `/detailed-animation2` | Yes | (none yet) |
| 10 | Motion Cards: UI and KPI cards, counting numbers, charts, beat-cut on flat colours | `/motion-cards` | Optional | (none yet) |
| 11 | Neon Glass UI Motion: dark glowing glass UI, flow diagrams, 3D dashboards | `/neon-glass-ui-motion` | Optional | (none yet) |

GrowKaz Stickman also includes four helper skills that run single stages of its pipeline: `/new-video` (set up and time the voiceover), `/video-styles` (compare looks), `/render-video` (build and render shots), `/video-sound` (music and sound effects).

## How to ask
- "Make a 30-second stick-figure video about why cats purr."
- "Use /kurzgesagt to show how many Earths fit inside the Sun."
- "Here is my voiceover, turn it into a GrowKaz Stickman video in 9:16."
- "Make a map-route clip from home to the gym, 2.8 km, 9 minutes."

Most styles render vertical 9:16 reels; the full-video styles (GrowKaz Stickman, 3D Kaz, 2D Motion) also do 16:9.

Version 0.1.0
