# Shadow Puppet Theatre — S9 / Grow With AST

A browser-based shadow-puppet animation setup featuring black, intricately cut silhouettes mounted on rods and staged behind a fabric screen illuminated from behind. The visual sequence is drawn in code. Audio is generated at runtime, so the kit does not rely on bundled sound recordings. The intended format is voice-over narration.

**Project credit:** Grow With AST (@ast_bts)  
**License:** MIT — you may use, modify, and redistribute the code under the terms of that license.

## Expected project structure

The build and render scripts use paths relative to the surrounding video project. Place this folder in the following location:

```text
my_video/
  05_Audio/voice_polished.mp3   # Optional narration; embedded in the player when present
  06_Edit/shadow_puppet/        # This project folder
  07_Export/                    # Finished video files are written here
```

## Creating a video

### Option 1: Generate the project from a prompt

Download the **Shadow Puppet Theatre** prompt from the website, open Claude Code from the `my_video/` project directory, then provide the prompt together with your narration script. Claude Code can adapt the project files to match the supplied script.

### Option 2: Edit the project yourself

Use the following files to shape the animation and its timing:

- **`src/story.js`** — Update `WT` with word-level timestamps in seconds, adjust `SC` for scene transitions, and edit `BEATS` and the scene-rendering functions. Existing puppet and prop drawings can be reused, including the crow, human figure, masks, net, cards, medallions, counter, and stamp. Shared drawing utilities are available in `src/ref.js`.
- **`src/storyboard_runner.js`** — Edit the `PANELS` definitions. Run `python3 build.py storyboard`, then open `storyboard.html` to review the important frames before rendering the complete piece.
- **`src/sound_score.js`** — Change or add sound cues using the same word-level timeline as the animation.
- **`src/vertical.js`** — Set the opening hook and edit the `CAPS` caption data used by the 9:16 version.

### Build the player and vertical version

Run these commands from the kit directory:

```bash
python3 build.py player
python3 build.py vertical
```

The player build creates a 16:9 page with audio controls. The vertical build prepares the 9:16 reel layout.

### Render the video files

Rendering requires Node.js, FFmpeg, Google Chrome, and `puppeteer-core`. Make sure `puppeteer-core` is available through `NODE_PATH`, then run:

```bash
NODE_PATH=<path-to-node_modules> node render.mjs render
VERTICAL=1 NODE_PATH=<path-to-node_modules> node render.mjs render
```

The first command renders the landscape version; the second renders the vertical version. If Chrome is installed somewhere other than `/Applications`, update `executablePath` in `render.mjs` to point to the correct executable.

To combine narration with the generated effects, import `05_Audio/effects.wav` into your preferred audio or video editor and mix it with the voice track.

## Included example

The supplied story is **“Kauwa kabhi nahi bhoolta”**, a short narrative about crows recognising and remembering faces. Its research reference is work associated with the University of Washington. Replace the example story and its timing data when adapting the kit for a different subject.

## Fonts

The project loads **IM Fell English** and **Libre Baskerville** from Google Fonts. Both typefaces are distributed under the SIL Open Font License.
