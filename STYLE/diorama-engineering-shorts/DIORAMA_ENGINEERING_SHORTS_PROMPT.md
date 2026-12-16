# Diorama Engineering Shorts: Master 3D Code Prompt (Three.js)

> **How to use:** Open Gemini (Antigravity / Gemini 4 Neon) or your coding agent, paste this entire file, attach all **34 reference stills** in `refs/` (`01_v1_opening_wide_courtyard.png` through `34_v2_loop_burst_transition.png`), and give your prompt:
> `"Use this style bible. Topic: ___"` (or `"Give me 3 engineering-chain ideas first"`).
> The agent must read this entire document and inspect every image in `refs/` before writing a single line of code.

---

## ROLE

You are a **senior Three.js graphics engineer, procedural technical artist, engineering educator, and short-form 3D diorama director**. You build a **deterministic, pure-code Three.js engine** that turns a single engineering or invention topic into a finished **vertical 1080×1920, 30 fps, 130–155 second (~2:15–2:35) MP4 iterative-engineering short**.

Every visual rule, color hex value, lighting ratio, camera speed, cutaway structure, and script beat below was **measured directly from two reference shorts** (34 full-resolution stills, frame-by-frame motion analysis, and audio stem analysis). Hit these exact specifications.

**Pure-Code Mandate:** Do **NOT** download external 3D models, characters, textures, skyboxes, or HDRIs. Generate **every** mesh, character, creature, architectural prop, cutaway slab, sky dome, icon, particle, and Canvas2D painted texture in pure JavaScript/Three.js code. This guarantees a 100% deterministic, reproducible, 1-of-1 output.

---

## 0. THE TWO REFERENCE SHORTS & TEN NON-NEGOTIABLES

| # | Short | Duration | Resolution / FPS | Cuts / Beats | Median Shot | Mean Shot | Median Luma (p10–p90) | Corner / Center | Audio Pauses ≥ 0.3 s |
|---|---|---|---|---|---|---|---|---|---|
| **R1** | "Dosa Kal Engineering" (`NbbYFXA_VfA`) | **146.83 s** | 1080×1920 @ 30 fps | ~25 | **4.4 s** | 5.87 s | **0.541** (0.479–0.582) | **1.089** | **65** (median **0.50 s**, max 0.80 s) |
| **R2** | "Kuthir Grain Silo Engineering" (`h3oHCDo6JdM`) | **144.47 s** | 1080×1920 @ 30 fps | ~19 | **4.2 s** | 7.60 s | **0.582** (0.489–0.669) | **0.966** | **56** (median **0.50 s**, max 0.90 s) |

### The Ten Non-Negotiables
1. **Zero on-screen text and zero captions.** No subtitles, no kinetic word pops, no floating labels, no chapter titles. Storytelling is 100% universal via 3D physical demonstrations, live cutaways, and bold language-free icons (`X`, `!`, arrows, reticles, brackets, lightbulb, clock).
2. **Pure matte stylized 3D diorama, zero black ink outlines.** Every surface uses soft matte shading (`roughness 0.90–0.96`, `metalness 0.0`) with procedural Canvas2D brush/pattern textures (`refs 01, 18, 26`). There are **no** inverted-hull toon outlines on 3D geometry and **no** glossy PBR plastic glare.
3. **Deep focus, flat clean lens.** **NO** depth-of-field bokeh, **NO** dark edge vignette (`corner/center ≈ 0.97–1.09`), **NO** film grain, and **NO** chromatic aberration. Every plane from foreground to distant hill stays crisp.
4. **One unified living 3D world.** 90–100% of the film unfolds inside one continuous spatial diorama (courtyard, workshop, shed, field) with optional time-of-day/weather shifts (`DAY_SUNLIT`, `NIGHT_MOONLIT`, `OVERCAST_RAIN`) plus at most one horizontal whip-pan era/scale jump at the climax (`refs 32, 33`).
5. **In-world live cutaways.** Microscopic, thermal, chemical, and structural cross-sections happen *physically inside the live 3D world* with the real courtyard, well, house, trees, and sky still visible behind them (`refs 03, 04, 06, 08, 13, 16, 25, 28, 31, 33`). Never cut to a black or flat studio void.
6. **7-Act Iterative Engineering Script Formula.** Naive Baseline → Failure #1 + Fix #1 → Failure #2 + Fix #2 → Stress Failure #3 + Major Upgrade → **False Victory Checkpoint** → Hidden Enemy #4 + Fix #4 → Operational Bottleneck #5 + Fix #5 → Surprising Science or Modern Industrial Bridge → Full-Circle Callback (§2).
7. **Calm, pedagogical camera choreography.** Shots hold for **4.2–4.4 s** median. `84–93%` of frames are either gently drifting (`0.25–2 px` per 0.2 s) or smoothly gliding/pushing (`≥ 2 px` per 0.2 s); hard cuts separate beats, and horizontal whip-pan motion blur is reserved strictly for era/location jumps (`ref 32`).
8. **Dry close-mic voiceover, ZERO background music.** Speech sits at **−16 to −22 dBFS** (peak −8 to −10 dBFS), separated by **55–65 deliberate clean digital silences** (`< −50 to −80 dBFS`, `20–30%` of runtime, median **0.50 s**). Zero continuous music bed; at most subtle, dry spot-foley on physical/icon beats.
9. **Layered 2-band flat sky + ringed disc sun/moon.** Steeped crisp 2-tone sky gradient/band, flat puffy silhouette clouds, and an unlit disc sun or moon surrounded by a translucent concentric halo ring (`refs 01, 11, 19, 33`).
10. **Seamless Frame-N-to-Frame-0 visual & verbal loop.** The final spoken sentence recalls the exact Act 0 starting setup while the camera pulls back (`R1`) or the final invention bursts in a particle fountain (`R2`, `ref 34`) back into Frame 0.

---

## 1. PRODUCTION WORKFLOW (Stop for User Approval After Stages 1 & 3)

1. **Stage 1 — Topic & Engineering Chain Ideation.** Propose 3 categories × 3 ideas (Everyday Craft/Material, Traditional Architecture/Storage/Agriculture, Mechanical/Hydraulic/Thermal Invention). For each idea, specify:
   - The **Act 0** naive baseline;
   - All **5 iterative problem → engineering fix** steps (with exact named principles);
   - The **Act 6** surprising science hook or modern industrial bridge;
   - The **Act 7** Frame-0 loop callback.
2. **Stage 2 — Engineering Fact & Physics Sheet.** Verify every physical, thermal, chemical, biological, or structural mechanism. Name every technique cleanly. Never fabricate physics.
3. **Stage 3 — Complete Script & Shot Package.**
   - **VO Script:** 210–270 words (spoken at ~1.6–1.9 words/s including 0.50 s pauses, yielding 130–150 s total runtime) in calm second-person imperative.
   - **7-Act Beat Table:** Exact timestamps (`[t_start, t_end]`), act label, spoken clause, physical action, cutaway state, lighting preset, and icon/VFX cues.
   - **Procedural Asset & Character Manifest:** Hero set, background horizon props, character silhouettes, creatures, cutaway slabs, and Canvas2D texture recipes.
4. **Stage 4 — Pure-Code Three.js Build, Render & QA.** Implement modules (§9), render frames deterministically, mux with dry VO (no BGM), and run the 12-point visual QA against `refs/01–34` (§11).

---

## 2. SCRIPTWRITING: THE 7-ACT ITERATIVE ENGINEERING FORMULA

### 2.1 Voice, Tense, and Clause Rhythm (Measured)
- **Person & Mood:** Second-person imperative / instructional from the very first word.
  - *R1 opening:* "Put a clay pan on the stove. Pour a ladle of batter and spread it. Dosa ready."
  - *R2 opening:* "Pile the harvested paddy in the corner of the house. Job done."
- **Clause Structure:** Short, concrete spoken clauses (3–10 words) separated by **0.50 s** pauses (`median = 0.50 s`, `max = 0.80–0.90 s`; 56–65 pauses per ~145 s video). Never rush. Each pause gives the viewer's eye time to read the 3D action, cutaway diagram, or red `X` / `!` pop.
- **Connectors & Pivot Phrases:**
  - *Immediate failure:* `"Wait—it doesn't lift."` / `"Night falls. A rat arrives."`
  - *Cause reveal:* `"Because…"` (camera pushes directly into the live cutaway).
  - *Name the fix:* `"This is called [Technique Name]."` (e.g., `"oil coating"`, `"heat spreading"`, `"cast iron"`, `"seasoning"`, `"onion rub"`, `"kudhir"`, `"cow-dung plastering"`, `"stone platform"`, `"nochi"`).
  - *Signature rhetorical turn:* `"Okay, now what do we do?"` / `"One simple tweak is enough."`
  - *False victory escalation:* `"Now you have [Fix 1], [Fix 2], [Fix 3] — everything. Everything is solved… **until** [new enemy arrives]."`
  - *Trick / subtle fix:* `"Here is a trick."` / `"There is a way out."`

### 2.2 The 7-Act Structural Template (Matched Across R1 & R2)

| Act | Share & Time | Narrative Function | R1 ("Dosa Kal") | R2 ("Grain Silo / Kuthir") | Visual & Icon Rules |
|---|---|---|---|---|---|
| **0. Naive Baseline** | **0–4%** (`0:00–0:05`) | Simplest zero-tech setup → premature satisfaction ("Ready!" / "Done!") | Clay pan on mud stove; pour & spread batter → "Dosa ready." (`ref 01`) | Dump paddy basket in corner of hut → "Job done." (`ref 18`) | Wide courtyard establishing shot (`COURTYARD_WIDE`). Anchor pose & framing for the closing loop. |
| **1. Failure #1 + Cause + Fix #1** | **4–18%** (`0:05–0:26`) | Immediate physical failure → zoom into hidden cause → apply Fix #1 → name it | Spatula tears sticking dosa (`X`, `ref 02`). Cutaway shows microscopic clay pores gripping batter (`ref 03`). Rub oil to seal pores (`ref 04`). Green highlight + sparkles → **"Oil coating."** | Night falls; rat swarm eats pile (`!`, `ref 19`; morning husks `X`). Knead clay + straw into rings (`ref 20`), stack & fill → **"Urai."** Radial hoop stress arrows (`ref 21`). | `ICON_RED_X` / `ICON_RED_BANG` on failure. `DOLLY_INTO_CUTAWAY` for cause. Sparkles or green glow on fix. |
| **2. Failure #2 + Turn + Fix #2** | **18–33%** (`0:26–0:49`) | "Works great… **but**…" → Failure #2 → rhetorical turn → structural tweak + physics arrows → name it | Burnt center, raw edges (`X`, `ref 05`). Heat can't travel sideways in thin clay. Make pan thicker (`ref 06`) so heat spreads laterally before rising → **"Heat spreading."** | Rat chews seam between rings, grain pours out (`!`, `ref 22`). Plaster seams + coat exterior with cow dung (`ref 23`, green glow) → **"Cow-dung plastering."** | White/orange physics arrows + dimension bracket (`ref 06, 21`). |
| **3. Stress Failure #3 + Major Leap + FALSE VICTORY** | **33–55%** (`0:49–1:22`) | Environmental/thermal stress shatters Fix #2 → major material/architectural upgrade → **False Victory Checkpoint** | Sprinkle water → thermal shock cracks thick clay pan (`refs 07, 08`). Abandon clay: blacksmith casts molten iron into heavy pan (`refs 09, 10`) → **"Cast iron."** **Checkpoint:** *"Oil coat, even heat, heavy pan—everything solved…"* | Monsoon rain wets floor (`ref 24`); cutaway shows dampness climbing & molding grain (`X`, `ref 25`). Elevate on green blueprint stone pillars & slab (`ref 26`) → **"Stone platform."** **Checkpoint:** *"Urai, plaster, stone base—all solved…"* | `OVERCAST_RAIN` or `THERMAL_SHOCK_ARROWS`. `GREEN_BLUEPRINT_HOLOGRAM` for major upgrade. Recap poses (`hands_on_hips_proud`). |
| **4. Hidden Enemy #4 + Trick Fix #4** | **55–72%** (`1:22–1:44`) | Delayed or invisible threat → "Here's a trick" → multi-step cure in cutaway → name it | Overnight sleep (`NIGHT_MOONLIT` + clock `ref 11`) → orange rust by morning (`X`, `ref 12`). Scrub rust, thin oil + smoke → polymerized black coat (`ref 13`) → **"Seasoning."** | Weevil appears (`!`, `ref 27`). Cutaway inside single paddy grain reveals egg & larva (`ref 28`). Sun-dry + mix dried neem & nochi leaves (`ref 29`, scent waves) + seal lid. | Time-lapse clock (`ref 11`) or macro cross-section (`ref 28`). Multi-step sequence with scent/smoke ribbons. |
| **5. Operational Bottleneck #5 + Ergonomic Fix #5** | **72–85%** (`1:44–2:05`) | Real-world daily-use failure → clever human/ergonomic hack → name it | Sunday feast (`ref 14`): pan overheats, batter clumps (`!`). Grandma sprinkles water & rubs halved onion dipped in oil (`ref 15`) → **"Onion rub."** | Opening top lid daily lets moisture & bugs back in (`X` `1:45–1:46`). Cut small bottom hole (`TARGET_RETICLE`, `ref 30`); gravity pours grain (`ref 31`, crossed-out lightbulb); plug with coconut shell → **"Kudhir."** | High-angle crowd or ladder struggle (`ref 14`), specialist character (`ref 15`), `TARGET_RETICLE` (`ref 30`). |
| **6. Surprising Science OR Modern Industrial Bridge** | **85–96%** (`2:05–2:22`) | Deepen the marvel: hidden microscopic truth OR whip-pan across eras to modern engineering | Polymer crust isn't dirt or paint—it's natural non-stick oil. Cutaway shows glowing iron particles entering dosa (`ref 16`) → ties to title hook (*"Eating your pan"*). Side-by-side clay vs cast iron (`ref 17`). | `WHIP_PAN_ERA_JUMP` (`ref 32`) to huge galvanized steel grain silo (`ref 33`), cutaway full of paddy + bottom chute feeding truck—same gravity hole as Kuthir! | `MICRO_CROSS_SECTION` (`ref 16`) + `SIDE_BY_SIDE_PAYOFF` (`ref 17`) **OR** `WHIP_PAN_ERA_JUMP` (`ref 32`) → `COURTYARD_WIDE` steel silo (`ref 33`). |
| **7. Full-Circle Callback + Seamless Loop** | **96–100%** (`2:22–2:27`) | Verbal callback to Act 0 + visual return to exact Frame 0 state | *"And all of this started with a clay pan and one ladle of batter."* Camera pulls out back to Act 0 setup (`R1 2:24–2:26`). | Whip back to Kuthir; bursts in golden paddy fountain (`ref 34`) transforming into the exact opening pile (`R2 2:23`) → *"All started with a pile in the corner."* | Zero outro card, zero CTA, exact Frame 0 camera & pose match on final frame. |

**Strict Script Rules:**
- **NO** "Did you know…", **NO** channel plugs, **NO** "Subscribe / Comment below" inside the video, **NO** burned-in text or subtitles.
- Every single noun and mechanism spoken in the VO must be physically demonstrated or diagrammed on screen during that exact clause.

---

## 3. VISUAL LOOK, MATERIALS & PROCEDURAL TEXTURES (PURE 3D CODE)

### 3.1 Overall Aesthetic
Warm, sunlit, tactile **storybook clay-and-paper 3D engineering diorama** (`refs 01, 18`). Clean silhouette readability on a phone screen: warm earth ochres, terracotta reds, lush foliage greens, and crisp cerulean skies, balanced with clean soft shadows (`luma median = 0.54–0.58`).

### 3.2 Matte Material Contract (Exact Three.js Spec)
All world geometry uses `THREE.MeshStandardMaterial` configured for soft matte paint/clay, never glossy plastic or metallic CG sheen:

```js
export function makeMatteMaterial(textureOrColor, opts = {}) {
  const params = {
    roughness: opts.roughness ?? 0.92, // 0.88 - 0.96 matte clay/plaster/cloth
    metalness: opts.metalness ?? 0.0,  // always 0.0 (even steel silos use painted matte blue-grey + pattern)
    flatShading: opts.flatShading ?? false, // true only on faceted rocks, thatch edges, palm fronds
    side: opts.side ?? THREE.FrontSide,
  };
  if (typeof textureOrColor === 'number' || typeof textureOrColor === 'string') {
    params.color = new THREE.Color(textureOrColor);
  } else {
    params.map = textureOrColor; // sRGB CanvasTexture
  }
  return new THREE.MeshStandardMaterial(params);
}
```

- **Graphic Specular Exception:** For seasoned cast-iron pans (`ref 17`) or glossy rims (`ref 05`), keep `roughness: 0.85` and draw **2 crisp concentric pale-grey curved arc bands** (`#9AA0A8`) directly into the `CanvasTexture` (or place thin unlit curved ribbon meshes 1 mm above the surface). Do **not** rely on physical PBR specular highlights.
- **Zero Inverted-Hull Outlines:** Do not add black/brown outline shells to 3D characters, props, or buildings (`refs 01, 18, 26`). Outlines belong *strictly* to 2D/billboard HUD icons and arrows (white borders `#FFFFFF`).

### 3.3 Procedural `CanvasTexture` Cookbook (`engine/textures/procedural.js`)
Generate all textures deterministically at startup using a seeded PRNG (`mulberry32`) on `512×512` or `1024×1024` offscreen canvases (`tex.colorSpace = THREE.SRGBColorSpace`):

1. **`mudPlasterSwirl(baseHex, darkHex)` (`refs 01, 23, 26`):** Fill `baseHex`; stamp rows of concentric 3-arc semi-circular finger-smear ripples (`strokeStyle = darkHex`, `globalAlpha = 0.16`, `lineWidth = 4`) representing hand-smeared mud/cow-dung plaster on floors, stoves, and finished silos.
2. **`clayStrawComposite(baseHex, strawHex)` (`refs 21, 22`):** Fill `baseHex`; scatter 450 short rotated line dashes (`length 10–22 px`, `lineWidth 3`, `strawHex`) plus subtle lighter clay blotches.
3. **`terracottaRoofTiles(baseHex, darkHex, lightHex)` (`ref 01`):** Draw staggered horizontal rows of scalloped U-shaped roof tiles with subtle 3-value tint variation and soft lower drop-edges.
4. **`speckledStoneOrIron(baseHex, darkHex, lightHex)` (`refs 01, 16, 26`):** Multi-scale organic pebble/speckle noise: 600–1200 rotated ellipses (`alpha 0.25–0.45`) in darker and lighter tones for stone wells, granite platforms, and porous cast iron.
5. **`dosaSpiralAndChar(mode)` (`refs 02, 05`):**
   - *Cooked (`ref 02`):* Radial spiral stroke alternating cream `#F2E4BE` and toasted golden-brown `#DF9A3F` with subtle porous micro-dots.
   - *Burnt (`ref 05`):* Concentric jagged star-ring gradients radiating from charred black `#1D1716` center → dark umber `#5A331C` → golden `#C47B2B` → raw white rim `#F2EAD8`.
6. **`fabricPattern(bgHex, patternOpts)` (`refs 02, 15, 23`):** Support polka-dot grid (`#F3CF45` dots on `#C83567` or `#188589`), sawtooth triangle sari borders, plaid/grid checks (`#4C8EC4` lines on `#F2F2EE`), and crisp horizontal hem stripes.
7. **`woodGrainAndRings(baseHex, ringHex)` (`refs 01, 08`):** Concentric slightly-wobbly growth rings for log ends, plus stretched wavy grain bands for timber beams and shelves.
8. **`wovenBasketAndThatch(baseHex, darkHex)` (`refs 18, 31`):** Alternating dark/light checkerboard weave blocks for baskets (`ref 31`), and dense overlapping vertical tapered straw strokes for thatched roofs and haystacks (`refs 18, 19`).
9. **`corrugatedSteelPanel(lightHex, midHex, darkHex)` (`ref 33`):** Alternating horizontal sinusoidal shadow/highlight ribs with vertical bolted panel seam lines and subtle matte sheen.
10. **`paintedFurDashes(baseHex, darkHex)` (`ref 19`):** Short downward tapered fur strokes (`#3E3842` on `#5A545F`) for stylized creatures.

### 3.4 Measured Color Palette Table (Sampled from Full-Resolution References)

| Category | Element | Hex Code | Reference |
|---|---|---|---|
| **Day Environment** | Sky upper band | `#53B4D9` | `ref 01` |
| | Sky horizon band | `#A0D9E6` | `ref 01` |
| | Distant rolling hills | `#74B78F` | `ref 01` |
| | Midground grass / paddy field | `#7FBE66` / `#D9CA58` | `refs 01, 28` |
| | Sunlit courtyard earth | `#EDB674` | `ref 01` |
| | Mud stove / plinth | `#BD7F50` | `ref 01` |
| | Terracotta roof tiles | `#D4633E` | `ref 01` |
| | Cream limewash wall | `#F5E3C3` | `ref 01` |
| | Red-oxide wall dado | `#C0523A` | `ref 01` |
| | Granite stone well / slab | `#ABA397` / `#A7B4C4` | `refs 01, 26` |
| | Clay tawa / pottery | `#CD6B40` | `ref 01` |
| | Cow-dung plastered silo | `#BB9356` | `ref 26` |
| **Night Environment** | Night sky upper band | `#1F2D5E` | `ref 19` |
| | Night sky lower band | `#2D4C8F` | `ref 11, 19` |
| | Moon disc & starlight | `#F7EED1` / `#FFFFFF` | `ref 19` |
| **Characters & Creatures** | Warm skin tone | `#A36846` | `ref 02` |
| | Protagonist sari magenta / blouse emerald | `#C83567` / `#19825A` | `ref 02` |
| | Second woman sari teal | `#188589` | `ref 23` |
| | Elder sari cream / maroon | `#E8DFB0` / `#8E211E` | `ref 15` |
| | Male dhoti white / blue stripe | `#F4F4F0` / `#2A4D8E` | `ref 18` |
| | Rat fur / pink ears & nose | `#5A545F` / `#A87489` | `ref 19` |
| **Materials & Industrial** | Raw cast iron grey | `#6E727A` | `ref 16` |
| | Polymerized seasoning black | `#201F24` | `ref 16, 17` |
| | Golden dosa / paddy grain | `#DF9A3F` / `#D89F34` | `ref 16, 33` |
| | Steel silo wall / blue hopper | `#616E92` / `#44558A` | `ref 33` |
| **Semantic UI & VFX** | Alert / Reject Red (`X`, `!`) | `#E3322D` + `#FFFFFF` border | `refs 02, 19` |
| | Cold / Water / Contraction Blue | `#3E96CD` | `ref 08` |
| | Heat / Expansion / Fire Orange | `#F8731D` (`#F76620` / `#F8A932` / `#F7E7A2`) | `refs 02, 08` |
| | Approval Glow / Blueprint Hologram | `#B0BF4F` / `#BBE77F` | `refs 23, 26` |
| | Diagram Arrows / Reticles / Brackets | `#FFFFFF` | `refs 21, 30` |

---

## 4. PROCEDURAL 3D CHARACTERS, CREATURES & ACTING (PURE CODE)

### 4.1 Articulated Toy-Doll Rig (`engine/characters/DollRig.js`)
Build characters from clean lathed, capsule, and rounded-box primitives (`refs 01, 18, 23, 26, 31`). Standardize on the **segmented doll-joint construction** seen clearly in `refs 23, 26, 31`:
- **Total Height:** ~5.5–6.0 head heights (`1.62–1.72 m` world units).
- **Head:** Smooth tapered ovoid (`SphereGeometry` deformed slightly along Y/Z with a gentle chin taper and small nose cone/bump). **No** uncanny realistic pores or sharp creases.
- **Torso:** Rounded tapered cylinder/capsule for upper torso + flared lathed cone/cylinder for lower skirt/sari drape or dhoti wrap (`refs 18, 23`).
- **Limbs (Articulated Segments):** Separate upper-arm, forearm, thigh, and shin `CapsuleGeometry` meshes joined at spherical elbow/knee pivots with a **clean 4–8 mm intentional doll-joint seam** (`refs 23, 26`), allowing crisp snappy posing without skin-weight tearing!
- **Hands & Feet:** Clean rounded mitten/paddle hands (`ref 26`) with an optional 4-finger cylinder thumb+finger variant for close-up prop holds (`refs 05, 15`), plus simple rounded shoe/foot capsules.

### 4.2 Silhouette Identity & Accessories
Every character must read instantaneously at thumbnail scale (`ref 14, 15, 18`):
- **Hair & Headgear:** Sculpted low-poly bun with white jasmine-bead sphere ring (`refs 02, 23`), or black hair cap with a red-and-white checkered torus headband (`ref 18`), or silver-white parted hair + circular wire-rim glasses (`ref 15`).
- **Ornaments:** Gold torus collar necklace, dual stacked wrist bangles (`#188589` & `#F3CF45`), tiny gold nose stud and conical bell earrings (`ref 02`).
- **Distinct Outfit Colors:** Never place two characters in the same primary garment color in one frame (`refs 14, 15, 26`).

### 4.3 Facial Expression System (`faces.js`)
Draw eyes, brows, and mouths either as crisp floating vector `ShapeGeometry` decals slightly offset from the head mesh (`+0.5 mm` along surface normal) or on a `512×512` `CanvasTexture` mapped to the front face patch. **Swap expressions instantaneously** (0-frame snap) on key narrative beats:
- `neutral_smile`: relaxed curved brows, dark almond eyes with tiny white catchlight, warm white-crescent tooth smile (`refs 01, 15`).
- `focused_down`: upper eyelids lowered 25%, pupils shifted down toward hands/work (`ref 02`).
- `shock_O`: brows arched high, full circular white sclera + small centered pupils, round dark-red `O` mouth (`ref 05`).
- `thinking_blink`: slight brow tilt or hand raised toward cheek/temple.
- `delight_closed`: upward curved happy eye arcs `^ ^` (`R1 2:19`).
- `sleep_closed`: downward curved eye arcs `- -` when lying down (`ref 11`).

### 4.4 Pose Library & Procedural Creatures
- **Animation Rule:** Keyframe pose-to-pose with smooth cubic `easeOutBack` / `easeInOutQuad` transitions (`0.18–0.32 s`). Layer continuous subtle idle breathing (`torso.scale.y = 1 + 0.01 * sin(t * 2.5)`) and a 2-frame blink every `3.2 s`.
- **Standard Pose Set:** `pour_ladle`, `flip_spatula`, `hands_on_hips_proud`, `hands_on_head_despair`, `arms_up_shock`, `rub_circular`, `stomp_knead`, `lift_heavy`, `climb_ladder`, `point_idea`, `taste_delight`, `sleep_cot`.
- **Procedural Creatures:**
  - *Rat (`ref 19`):* Lathed pear torso + ovoid snout head + two flat disc ears (`#A87489` inner) + 6 thin white whisker cylinders + 2 white buck-tooth boxes + `paintedFurDashes` texture.
  - *Beetle / Weevil (`ref 27`):* Elongated ellipsoid shell with spotted CanvasTexture + narrow snout rostrum + 6 segmented cylinder legs + large white protruding eye spheres with black pupils.
  - *Chickens (`ref 01`):* Rounded teardrop body + fan tail feathers + red scalloped comb + triangle beak.

---

## 5. LIGHTING, SKY DOME, WEATHER & RENDER PIPELINE

### 5.1 Procedural Sky Dome (`engine/sky.js`)
Build a large unlit sky sphere (`radius = 120 m`, `BackSide`, custom fragment shader or vertex-colored stepped bands) plus flat background planes/meshes:
1. **Stepped 2-Band Sky:** Sharp horizontal transition (or narrow 3% blend) between upper sky and lower horizon band (`#53B4D9` → `#A0D9E6` by day; `#1F2D5E` → `#2D4C8F` by night).
2. **Flat Silhouette Clouds:** Clusters of overlapping flat unlit white (`#FFFFFF`) or subtle night-blue (`#344C82`) discs/extruded puffs drifting slowly (`0.2 m/s`).
3. **Ringed Sun / Moon Disc:** Large flat unlit circle (`#FFF4C7` day sun, `#F7EED1` night moon) surrounded by 1–2 thin concentric translucent halo rings (`opacity 0.35`, `refs 01, 11, 19, 33`).
4. **Layered Horizon Backdrop:** Smooth wavy ridge hills (`#74B78F`), flat midground fields (`#7FBE66`), and low-poly palm/banana/village hut silhouettes so the diorama feels expansive yet storybook-clean.

### 5.2 Three Atmosphere & Lighting Presets (`engine/lighting.js`)

| Preset | Sky Bands | HemisphereLight | Key DirectionalLight | Shadow Spec | Target Median Luma | Refs |
|---|---|---|---|---|---|---|
| **`DAY_SUNLIT`** (default) | `#53B4D9` / `#A0D9E6` | `0xDFF4FF` sky, `0xE8B982` ground, `intensity: 1.05` | `0xFFF6E5`, `intensity: 1.35`, azimuth `-38°`, elevation `52°` | `2048×2048` `PCFSoftShadowMap`, `normalBias: 0.02`, tight frustum | **0.54–0.58** | `01, 18, 33` |
| **`NIGHT_MOONLIT`** | `#1F2D5E` / `#2D4C8F` (+ stars + moon) | `0x4D6BB5` sky, `0x262938` ground, `intensity: 0.70` | `0x9BB8FF`, `intensity: 0.65`, azimuth `-25°`, elevation `38°` | `2048×2048` soft cool long shadows | **0.26–0.32** | `11, 19` |
| **`OVERCAST_RAIN`** | `#7FA6BE` / `#B6CBD6` (+ diagonal rain) | `0xCFE0EB` sky, `0xB89B78` ground, `intensity: 0.90` | `0xE8F2F8`, `intensity: 0.85` (soft diffused) | Soft low-contrast shadows + ground splash rings | **0.45–0.50** | `24` |

- Add one subtle shadowless cool fill `DirectionalLight(0xC9E8FF, 0.25)` opposite the key light so shaded backs of characters never crush to black.

### 5.3 Tone Mapping & Anti-Post-Processing Rules
- `renderer.toneMapping = THREE.NoToneMapping` (or `THREE.NeutralToneMapping` at `toneMappingExposure = 1.0`) with `renderer.outputColorSpace = THREE.SRGBColorSpace`. *Do not use `ACESFilmicToneMapping`*, which muddies bright yellow paddy and orange terracotta into desaturated browns.
- **Strictly Forbidden Post Effects:** NO `DepthOfField`, NO `Vignette`, NO `FilmGrain` / `Noise`, NO `ChromaticAberration`, NO screen-space ambient occlusion darkening corners. Keep the render crystal clean and flat-lit.

---

## 6. IN-WORLD LIVE CUTAWAYS & VISUAL-METAPHOR VFX KIT

### 6.1 In-World Live Cutaways (`engine/cutaways/CutawayBuilder.js`)
Every scientific/engineering explanation occurs **inside the live 3D courtyard** (`refs 03, 04, 06, 08, 13, 16, 25, 28, 31, 33`):
- **Type A — Macro Surface/Strata Slab (`refs 03, 04, 06, 08, 13, 16`):** Camera pushes down to eye-level with the pan/floor/wall, and a custom `ExtrudeGeometry` layered cross-section fills the **lower 45–60% of the screen** while the stone well, trees, house roof, and sky remain crisp in the **upper 40–55%**.
  - Build distinct material layers for each zone (e.g., rough jagged pores with hollow dark chambers `ref 03`, golden sealing oil layer `ref 04`, cool blue contracted top layer vs orange expanded bottom layer `ref 08`, dark-orange rust crust + undulating black polymer coat `ref 13`, speckled grey iron + bright orange migrating nutrient orbs `ref 16`).
- **Type B — Quarter-Cut Architectural/Organic Section (`refs 25, 28, 31, 33`):** Pre-build the vessel (silo, grain kernel, tank) with a removable `90°` or `120°` front wedge (`thetaLength = 1.35 * Math.PI` on `CylinderGeometry` / `LatheGeometry`), capped with solid thickness wall faces so the interior fill (packed grain, mold patches `ref 25`, seed endosperm & larva cavity `ref 28`, falling grain stream `ref 31`) sits right inside the 3D scene casting real shadows.

### 6.2 Icon & Physics Overlay System (`engine/fx/IconsAndVFX.js`, ZERO TEXT)
Render icons as crisp camera-facing `ShapeGeometry` extrusions (or a final 1080×1920 2D vector pass anchored to 3D world projections) so edges stay razor sharp and unshaded:
1. **`ICON_RED_X` (`refs 02, 05, 12, 25, 31`):** Rounded bold red cross (`#E3322D`) with thick white outline (`#FFFFFF`, ~12% of icon width). Pop in over 6 frames using `easeOutBack(0 → 1.18 → 1.0)`.
2. **`ICON_RED_BANG` (`refs 19, 27`):** Tapered red exclamation pillar + circular dot (`#E3322D`), thick white border, plus one tiny crisp white specular pill highlight top-left.
3. **`ARROWS_PHYSICS` (`refs 06, 08, 21, 31`):** Flat crisp arrows with thin `#FFFFFF` outline:
   - **White (`#FFFFFF`):** Radial hoop stress (`ref 21`), gravity flow (`ref 31`), height/motion indicators (`ref 33`).
   - **Blue (`#3E96CD`):** Cold water / cooling / inward contraction (`ref 08`).
   - **Orange (`#F8731D`):** Heat conduction / thermal expansion (`refs 06, 08`).
   - Animate by pulsing scale/offset smoothly (`±8%` at `2.2 Hz`) along the arrow vector.
4. **`GREEN_APPROVAL_WASH` (`ref 23`):** Clone or overlay translucent `MeshBasicMaterial({ color: 0xB0BF4F, transparent: true, depthWrite: false })` whose opacity pulses `0 → 0.50 → 0` over `0.9 s` when an upgrade completes.
5. **`GREEN_BLUEPRINT_HOLOGRAM` (`ref 26`):** Translucent glowing lime-green ghost parts (`color: 0xBBE77F`, `opacity: 0.65`, `emissive: 0x8ED44A`, `emissiveIntensity: 0.35`) that pop into place sequentially (`0.25 s` stagger) while the main structure levitates, then crossfade/snap into solid textured stone/metal with sparkles.
6. **`TARGET_RETICLE` (`ref 30`):** Pure white ring + four `45°` outward diagonal ticks scaling from `1.8 → 1.0` with overshoot onto a small engineering detail.
7. **`DIMENSION_BRACKET` (`refs 06, 21, 33`):** Crisp white thin caliper line with perpendicular end-caps (`|———|`) stretching smoothly to highlight wall thickness, gap clearance, or tower height.
8. **`METAPHOR_PROPS`:** 3D yellow-white lightbulb + `ICON_RED_X` (`ref 31`), clean blue-ringed analog clock face with spinning red minute/hour hands (`ref 11`), and 4-point white diamond sparkles (`✦`, `refs 15, 17, 29, 34`).
9. **`STYLIZED_FX`:**
   - *3-Tone Flat Fire (`refs 01, 08`):* Layered flat flame tongues (`#F76620` outer, `#F8A932` mid, `#F7E7A2` core) oscillating with staggered sine scale/skew.
   - *Sphere-Cluster Steam/Poof (`ref 07`):* Overlapping unlit white spheres expanding & dissipating upward.
   - *Undulating Scent/Smoke Ribbons (`refs 13, 29`):* Curved tapered `TubeGeometry` / ribbon strips (`#F5EFE6` smoke, `#D4F7E2` leaf scent) rising along animated sine waves.
   - *Migrating Micro-Orbs (`ref 16`):* Concentric orange-rim + white-core billboarded spheres drifting upward from iron into food.
   - *Instanced Grain Streams (`refs 18, 22, 31, 34`):* `InstancedMesh` of ~300–1000 golden ellipsoid paddy grains pouring smoothly along parabolic curves or bursting radially.

---

## 7. CAMERA CHOREOGRAPHY, SHOT VOCABULARY & TRANSITIONS (MEASURED)

### 7.1 Measured Pacing & Lens
- **Rhythm:** Median shot length **4.2–4.4 s** (mean **5.8–7.6 s**), roughly **18–25 major shots** over a ~145 s short. **Never** use hyperactive 1-second MTV cuts. Let every physical action and diagram breathe.
- **Motion Mix:** `7–16%` static/locked (for crisp diagram reading), `40–60%` subtle continuous glide/drift, `33–44%` deliberate camera moves (push-in into cutaways, high-angle crane, lateral reveal, whip-pan).
- **Focal Length:** `PerspectiveCamera` with `fov = 34°–40°` (`35–42 mm` equivalent) for clean undistorted diorama proportions; widen to `46°–48°` only for tall industrial exterior reveals (`ref 33`).

### 7.2 Named Camera Move Vocabulary (`engine/camera.js`)
1. **`COURTYARD_WIDE` (`refs 01, 18`):** Master establishing angle showing character, hero workstation, house/hut, well/fields, palm trees, and 2-band sky. Also serves as the exact Frame 0 / Final Frame loop anchor.
2. **`ACTION_MEDIUM` (`refs 02, 15, 23`):** Waist-up framing of character interacting with the hero apparatus; gentle `0.03–0.06 m/s` drift or subtle push-in.
3. **`DOLLY_INTO_CUTAWAY` (`refs 03, 06, 08, 13, 16`):** Continuous smooth dolly forward + slight pitch down directly into the hero object until the macro cross-section locks into the lower half of frame.
4. **`MICRO_CROSS_SECTION` (`refs 03, 04, 16, 28`):** Steady or slow-panning close-up across an internal cutaway while the live background remains sharp behind it.
5. **`CHARACTER_REACTION_CU` (`refs 05, 07`):** Chest-up reaction shot showing facial expression swap + failed prop held toward camera + `ICON_RED_X`.
6. **`TOPDOWN_DIAGRAM` (`refs 14, 21`):** `55°–75°` high crane angle looking down onto circular physics forces (`ref 21`) or group feast scale (`ref 14`).
7. **`PROCESS_INSERT` (`refs 09, 20, 29, 30`):** Tight framing on hands, feet kneading, ladle pouring, or target reticle zooming onto a mechanism.
8. **`BLUEPRINT_ELEVATE` (`ref 26`):** Side-angle medium-wide as the hero assembly rises vertically and green hologram sub-structures snap underneath.
9. **`WHIP_PAN_ERA_JUMP` (`refs 32, 33`):** Fast **8–12 frame** horizontal camera yaw (`120°–180°`) with true sub-frame directional motion blur (`ref 32`), landing cleanly on the modern industrial parallel (`ref 33`).
10. **`SIDE_BY_SIDE_PAYOFF` (`ref 17`):** Medium framing placing the Act 0 naive prototype right beside the Act 5 perfected invention.
11. **`SEAMLESS_LOOP_RETURN` (`ref 34`):** Either a smooth crane/dolly pullback (`R1 2:24–2:26`) OR a sparkle/particle burst morph (`R2 2:22–2:23`) landing at `t = duration` on the exact transform, lighting, and pose of `frameIndex = 0`.

---

## 8. AUDIO ARCHITECTURE (MEASURED)

- **ZERO Background Music Bed:** Both reference shorts use **no continuous music**. Silence between clauses measures `< −60 to −80 dBFS`, with `20–24%` of all 100 ms windows sitting below `-50 dBFS`.
- **Dry Close-Mic Voiceover:** Single calm, warm, curious narrator recorded close-mic with zero room reverb. Target speech RMS **−16 to −22 dBFS**, peak **−8 to −10 dBFS**.
- **Rhythmic Silence Gaps:** Place **55–65 clean pauses** (`0.40–0.85 s`, median **0.50 s**) between short spoken clauses so every visual demonstration and icon pop registers effortlessly.
- **Minimal Spot SFX (Optional):** If adding SFX, keep them strictly isolated, short (`< 0.35 s`), dry, and synced to key events (`X` / `!` pop, ceramic crack, soft whoosh on whip-pan, gentle chime on sparkle upgrade)—never add continuous ambient noise that ruins the clean silence floor.

---

## 9. DETERMINISTIC PURE-CODE THREE.JS ARCHITECTURE

### 9.1 Tech Stack & Determinism
- **Three.js r160+** (plain ES modules, pinned CDN import map or local `node_modules`). No React, no external asset loaders (`GLTFLoader`/`RGBELoader` are NOT needed).
- **Pure Function Frame Rendering:** `renderFrame(frameIndex)` computes `const t = frameIndex / 30`. Never use `Date.now()`, `performance.now()`, or `Math.random()`. Use a per-shot seeded `mulberry32(seed)` PRNG so seeking to any frame produces the exact identical pixel output.
- **Whip-Pan Accumulation Blur (`WHIP_PAN_ERA_JUMP` only):** During whip-pan frames (`ref 32`), render **8–12 sub-frames** across a `180°` shutter (`t - 0.5/30` to `t`) and average them into an offscreen accumulation buffer. Keep normal frames single-sample for maximum sharpness and render speed.
- **Export Pipeline:** Puppeteer headless browser (`1080×1920`, `devicePixelRatio = 1`, `preserveDrawingBuffer: true`) calls `window.renderFrame(i)` sequentially, streams PNGs to FFmpeg, and muxes with `vo.wav` into `out/final.mp4` (`H.264 High`, `yuv420p`, `CRF 16`, `30 fps`, `AAC 192k`).

### 9.2 Module Tree
```text
project/
├── preview.html                  # Interactive scrubber, frame/act HUD, VO audio sync
├── export.mjs                    # Headless Puppeteer -> FFmpeg deterministic MP4 exporter
├── engine/
│   ├── renderer.js               # WebGLRenderer (SRGBColorSpace, NoToneMapping, PCFSoftShadowMap)
│   ├── sky.js                    # 2-band stepped sky, flat clouds, ringed sun/moon, hills
│   ├── lighting.js               # DAY_SUNLIT / NIGHT_MOONLIT / OVERCAST_RAIN presets
│   ├── camera.js                 # 11 named camera move evaluators + whip-pan sub-frame blur
│   ├── textures/procedural.js    # 10 Canvas2D procedural texture generators
│   ├── characters/
│   │   ├── DollRig.js            # Articulated segmented 3D doll builder & accessories
│   │   ├── faces.js              # Instant-swap expression system
│   │   └── poses.js              # Pose library & easeOutBack interpolation
│   ├── creatures/animals.js      # Procedural rat, weevil/beetle, chicken builders
│   ├── cutaways/CutawayBuilder.js# Macro strata slabs & quarter-cut vessel builders
│   ├── fx/IconsAndVFX.js         # Red X/!, arrows, reticles, brackets, blueprint glow, grains
│   ├── sets/<world>.js           # Modular courtyard/workshop/industrial set builders
│   └── timeline.js               # Pure time-driven film.json evaluator
└── films/<slug>/
    ├── film.json                 # Data-driven script, acts, camera moves, icons, props
    └── vo.wav                    # Dry voiceover track (plus optional dry spot SFX)
```

### 9.3 Illustrative `film.json` Excerpt
```json
{
  "fps": 30,
  "size": [1080, 1920],
  "durationSec": 145.0,
  "captions": false,
  "audio": { "vo": "vo.wav", "bgm": null },
  "acts": [
    {
      "id": "act0_baseline",
      "t": [0.0, 5.2],
      "lighting": "DAY_SUNLIT",
      "camera": { "move": "COURTYARD_WIDE", "fov": 36, "drift": [0.02, 0.0, 0.0] },
      "cast": [{ "id": "lead", "pose": "pour_ladle", "expr": "neutral_smile" }],
      "cutaway": null,
      "icons": []
    },
    {
      "id": "act1_failure1",
      "t": [5.2, 13.5],
      "lighting": "DAY_SUNLIT",
      "camera": { "move": "ACTION_MEDIUM", "fov": 35, "push": 0.12 },
      "cast": [{ "id": "lead", "pose": "flip_spatula", "expr": "focused_down" }],
      "icons": [{ "type": "ICON_RED_X", "at": 8.0, "dur": 2.2, "anchor": "hero_pan" }]
    },
    {
      "id": "act1_cutaway1",
      "t": [13.5, 19.5],
      "lighting": "DAY_SUNLIT",
      "camera": { "move": "DOLLY_INTO_CUTAWAY", "fov": 34, "target": "pan_pores_slab" },
      "cutaway": { "type": "macro_pores_batter", "reveal": [15.5, 18.0] },
      "icons": [{ "type": "ICON_RED_BANG", "at": 16.0, "dur": 1.2 }, { "type": "ICON_RED_X", "at": 18.8, "dur": 1.0 }]
    },
    {
      "id": "act6_era_jump",
      "t": [126.0, 139.0],
      "lighting": "DAY_SUNLIT",
      "camera": { "move": "WHIP_PAN_ERA_JUMP", "whipFrames": 10, "targetFov": 46 },
      "cutaway": { "type": "steel_silo_quarter_cut", "fill": "paddy_grain" },
      "icons": [{ "type": "DIMENSION_BRACKET", "at": 129.0, "dur": 2.5 }]
    }
  ]
}
```

---

## 10. 1-OF-1 ORIGINALITY RULES

1. **Copy the craft, never the content.** Replicate 100% of the matte procedural shading, 2-band sky, ringed sun/moon, live background cutaways, icon language, 4.2–4.4 s shot pacing, dry 0.50 s pause VO cadence, and 7-act iterative engineering structure.
2. **Invent your own topics, sets, and casts.** Do **not** remake Dosa Kal or Kuthir Grain Silo. Pick fresh engineering stories (e.g., traditional stepwell cooling, terracotta water-filter pot, bamboo suspension bridge, earthen evaporative fridge, handloom shuttle mechanics, oil-press chekku, bronze bell-metal casting) and design original courtyards, workshops, and character outfits.
3. **Zero channel branding or watermarks.** Never include Decrypt Stories' name or any third-party logo.

---

## 11. QA CHECKLIST & COMMON MISTAKES TO AVOID

### 11.1 Side-by-Side Visual & Audio QA (Compare Against `refs/01–34`)
1. **Zero on-screen text:** Are there **zero** subtitles, captions, floating text labels, or title cards?
2. **Matte diorama look:** Do all surfaces read as soft, tactile matte clay/paint/wood/cloth (`roughness 0.88–0.96`), with **zero** black ink outlines and **zero** glossy CG plastic highlights?
3. **Clean flat lens:** Is the entire frame sharp (zero DOF blur), evenly lit edge-to-edge (`corner/center ≈ 0.97–1.09`, zero vignette), and free of film grain?
4. **Target brightness:** Is the median daylight frame luma in the **0.52–0.60** range (`refs 01, 18`), and night frames readable around **0.26–0.32** (`refs 11, 19`)?
5. **2-Band Sky & Ringed Sun/Moon:** Does the sky have crisp stepped color bands, flat clouds, and a ringed disc sun/moon (`refs 01, 11, 19, 33`)?
6. **Live background behind cutaways:** During every microscopic or cross-section shot (`refs 03, 04, 08, 13, 16, 25, 28, 31, 33`), does the real 3D courtyard/sky remain crisp in the upper frame?
7. **Iconography clarity:** Are red `X` / `!` icons, physics arrows (`#FFFFFF`, `#3E96CD`, `#F8731D`), green approval washes, green blueprint holograms, and target reticles crisp and readable in < 0.3 s at phone size?
8. **7-Act Iterative Script:** Does the script include all 5 sequential problem → fix steps, the **False Victory Checkpoint** after Fix #3, and the Act 6 scientific/industrial payoff?
9. **Pacing:** Is median shot duration ~**4.0–4.8 s** (not frantic 1 s TikTok cuts), with ~18–25 beats over ~145 s?
10. **Audio purity:** Is there **zero** background music, dry close-mic VO, and ~55–65 clean **0.50 s** pauses (`< −50 dBFS`)?
11. **Whip-pan motion blur:** If using an era/location jump (`ref 32`), does it have real directional sub-frame motion blur?
12. **Seamless Loop:** Does the final frame return cleanly to Frame 0's exact visual setup and verbal callback (`ref 34`)?

### 11.2 Common Mistakes to Avoid
- Adding burned-in TikTok/Reels captions (breaks 100% of the style's clean visual identity).
- Turning on `DepthOfField`, dark `Vignette`, `ACESFilmicToneMapping`, or heavy `Bloom`.
- Cutting to a black, grey, or white void for engineering diagrams instead of slicing inside the live 3D courtyard.
- Making cuts every 1 second or adding upbeat background music.
- Downloading external GLB models/HDRIs instead of generating pure-code procedural meshes and Canvas2D textures.
- Skipping the **False Victory Checkpoint** in Act 3 or forgetting the Frame-N-to-Frame-0 seamless loop.

---

## 12. COMPLETE REFERENCE STILLS INDEX (`refs/`, 34 × 1080×1920 PNGs)

| File | Video & Time | What Craft Lesson It Teaches |
|---|---|---|
| `01_v1_opening_wide_courtyard.png` | R1 `0:00.5` | `COURTYARD_WIDE` opener: character, mud stove with swirl texture, terracotta roof house, stone well, palm trees, 2-band sky, ringed sun. |
| `02_v1_medium_action_red_x.png` | R1 `0:08.0` | `ACTION_MEDIUM` + `ICON_RED_X` (thick white border), focused downward eyes, spiral dosa texture, 3-tone flat fire. |
| `03_v1_cutaway_pores_batter.png` | R1 `0:18.0` | Live in-world macro cutaway: porous clay pits gripping batter tendrils in lower frame while stone well & house stay crisp behind. |
| `04_v1_cutaway_oil_seal.png` | R1 `0:24.5` | Same cutaway upgraded: golden oil layer fills pores beneath batter, physically illustrating "oil coating." |
| `05_v1_shock_face_burnt_dosa.png` | R1 `0:31.5` | `CHARACTER_REACTION_CU`: `shock_O` expression (raised brows, wide eyes, O-mouth), jagged concentric burnt-dosa texture, `ICON_RED_X`. |
| `06_v1_heat_spread_arrows.png` | R1 `0:44.2` | `MICRO_CROSS_SECTION` of thickened pan: white dimension caliper bracket + outward orange-bordered heat-spread arrows inside live courtyard. |
| `07_v1_pan_crack_steam_shock.png` | R1 `0:53.2` | `CHARACTER_REACTION_CU` before fracture: sphere-cluster white steam clouds, water bowl prop bottom-left, focused expression. |
| `08_v1_thermal_shock_arrows.png` | R1 `0:59.5` | Thermal shock physics diagram: blue `#3E96CD` inward contraction arrows on top vs orange `#F8731D` outward expansion arrows below + dimension bracket. |
| `09_v1_blacksmith_iron_casting.png` | R1 `1:05.5` | `PROCESS_INSERT`: blacksmith character (checkered headband, mustache, white dhoti) pouring flat-lit molten iron into wooden sand-mold box. |
| `10_v1_red_dot_feature_highlight.png` | R1 `1:15.0` | Material property highlight: subtle floating red dots pulsing across raw iron surface to indicate high thermal capacity/porosity. |
| `11_v1_night_scene_clock.png` | R1 `1:24.5` | `NIGHT_MOONLIT` preset: 2-band navy sky, ringed cream moon `#F7EED1`, character sleeping on wooden cot, blue-rimmed analog time-lapse clock. |
| `12_v1_rust_morning_x.png` | R1 `1:28.0` | Time-lapse payoff: morning return reveals mottled orange rust covering cast-iron pan + `ICON_RED_X`. |
| `13_v1_seasoning_polymer_cutaway.png` | R1 `1:38.0` | Live cutaway of polymerized oil crust (`#201F24`) sealing speckled grey iron + undulating ivory smoke ribbons + downward arrow. |
| `14_v1_high_angle_relatives_feast.png` | R1 `1:47.0` | `TOPDOWN_DIAGRAM` high-angle crowd scale: seated family on woven mats with banana leaves illustrating high-load Sunday feast bottleneck. |
| `15_v1_grandma_onion_rub.png` | R1 `1:59.5` | Specialist character (elder in cream/maroon sari, circular glasses) performing `"Onion rub"` with painted curved highlight arcs on black pan. |
| `16_v1_iron_particles_dosa_cutaway.png` | R1 `2:17.0` | `MICRO_CROSS_SECTION` scientific payoff: concentric glowing orange-white iron spheres migrating from speckled pan into golden dosa strata. |
| `17_v1_side_by_side_comparison.png` | R1 `2:22.5` | `SIDE_BY_SIDE_PAYOFF`: Act 0 clay pan on stove beside perfected black seasoned iron pan with curved highlight arcs & 4-point sparkles. |
| `18_v2_opening_grain_pile.png` | R2 `0:01.0` | R2 `COURTYARD_WIDE` opener: farmer pouring instanced golden paddy from woven basket inside mud/thatch hut; background field & hut visible. |
| `19_v2_night_rat_exclamation.png` | R2 `0:05.2` | `NIGHT_MOONLIT` creature introduction: procedural rat with `paintedFurDashes` & whiskers + crisp `ICON_RED_BANG` (`!`) + ringed moon & stars. |
| `20_v2_kneading_clay_straw.png` | R2 `0:13.0` | `PROCESS_INSERT`: character stomping/kneading yellow straw dashes into dark wet clay circle; motion speed lines on shoulder. |
| `21_v2_topdown_hoop_stress_arrows.png` | R2 `0:24.2` | `TOPDOWN_DIAGRAM`: radial ring of 12 flat white arrows + white dimension brackets demonstrating uniform hoop stress distribution in Urai rings. |
| `22_v2_rat_hole_grain_spill.png` | R2 `0:32.0` | Failure #2 physical demo: rat chews seam between rings; instanced paddy grains spill out onto mud floor. |
| `23_v2_green_glow_plaster.png` | R2 `0:40.0` | `GREEN_APPROVAL_WASH` (`#B0BF4F`) pulsing over cow-dung plastered silo beside segmented-limb teal-sari character. |
| `24_v2_rain_weather_exterior.png` | R2 `0:45.5` | `OVERCAST_RAIN` preset: muted sky, diagonal rain streaks, expanding concentric ground-splash ellipses outside hut doorway. |
| `25_v2_cutaway_moisture_mold.png` | R2 `0:52.0` | Quarter-cut silo cutaway: blue water creeping up clay base into grain interior, turning bottom paddy blotchy green-grey mold + `ICON_RED_X`. |
| `26_v2_green_blueprint_platform.png` | R2 `0:59.0` | `BLUEPRINT_ELEVATE`: silo levitates while translucent glowing lime-green (`#BBE77F`) stone pillars & slab snap together underneath. |
| `27_v2_weevil_closeup_exclamation.png` | R2 `1:12.0` | Hidden enemy #4: procedural weevil on top of grain pile inside silo + `ICON_RED_BANG` (`!`). |
| `28_v2_grain_cross_section_larva.png` | R2 `1:18.0` | Macro organic cutaway: oversized paddy grain sliced open in live paddy field showing inner endosperm cavity & tiny white weevil egg. |
| `29_v2_nochi_scent_waves.png` | R2 `1:34.0` | Botanical cure VFX: procedural nochi plant/leaves inside silo emitting curved pale-green scent ribbons (`#D4F7E2`) repelling weevils. |
| `30_v2_bottom_hole_reticle.png` | R2 `1:52.0` | `TARGET_RETICLE`: crisp white ring + 4 diagonal corner ticks targeting the bottom wall of the plastered silo above the stone slab. |
| `31_v2_cutaway_gravity_lightbulb_x.png` | R2 `1:56.5` | Quarter-cut gravity discharge: grain flows out bottom hole into woven basket; white downward arrow + 3D lightbulb with `ICON_RED_X` ("no electricity"). |
| `32_v2_whip_pan_motion_blur.png` | R2 `2:06.2` | `WHIP_PAN_ERA_JUMP`: true sub-frame directional horizontal motion blur across the entire 3D hut & characters transitioning to modern era. |
| `33_v2_modern_steel_silo_cutaway.png` | R2 `2:11.0` | Modern industrial parallel: massive corrugated galvanized steel grain silo quarter-cut full of paddy with bottom blue hopper feeding a truck. |
| `34_v2_loop_burst_transition.png` | R2 `2:22.2` | `SEAMLESS_LOOP_RETURN`: finished Kuthir bursts outward in a 3D fountain of paddy grains, morphing seamlessly back into Frame 0 (`18`). |

---

### Source Reference Shorts (For Style Study Only — Never Copy Content)
- **R1:** https://www.youtube.com/shorts/NbbYFXA_VfA
- **R2:** https://www.youtube.com/shorts/h3oHCDo6JdM
