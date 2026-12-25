---
name: miniature-diorama
description: DEFAULT look for every कथा और रहस्य animated video, reel and short: a cinematic "miniature diorama" (tilt-shift toy world on a wooden plinth) built in Three.js with 10 layers — procedural noise terrain, softbox key light, bump mapping, instance scattering, roughness variation, water refraction, practical lights, volumetric smoke, miniature depth of field, bloom + colour grade — rendered frame-by-frame to MP4 with Hindi text cards. Use whenever the user asks for an animated video, reel, short or story scene, unless they name another style.
---

# Miniature Diorama style (default from Dec 2026)

Reference: the Instagram reel "Stop prompting 'make it cinematic'" (10 layers, tilt-shift train-station diorama).
Our version: Indian/Himalayan worlds (temples, villages, forts, battlefields, rivers) built as a tabletop model on a carved
wooden plinth, seen from a high angle with a long lens and shallow focus, so everything looks like a hand-made miniature.

Working template: `reel_styles/diorama/diorama.html` (देवभूमि का गाँव). Copy it per video and change the scene + timeline.

## The look (never skip)
- **Camera:** FOV 28–35°, high angle (camera y ≈ 0.6 × distance), slow orbit (≤ 0.03 rad/s) plus a gentle push-in. No fast cuts inside a scene.
- **Plinth:** a dark wooden base with a thin gold trim under the terrain. The edge of the board shows in wide shots.
- **Palette:** teal shadows, amber lights (grade shader). Emissive windows and lamps in every scene, even by day.
- **Depth of field:** focus on the hero object. Foreground and background blur (BokehPass aperture 0.003–0.006).
- **Life:** at least 3 moving things per shot: smoke, a flag, flickering lamps, water shimmer, tiny figures walking along a path.

## The 10 layers (each is code, not paint)
| # | Layer | Three.js |
|---|---|---|
| 01 | Procedural noise terrain | fBm Perlin heightmap, vertex colours by height (riverbed / grass / snow) |
| 02 | Softbox key light | RectAreaLight + shadow-casting DirectionalLight (PCFSoft, radius 6) + hemisphere fill |
| 03 | Bump mapping | noise CanvasTexture → `bumpMap` on stone / wood |
| 04 | Instance scattering | InstancedMesh, 20–30k moss / grass clumps grown only where height and slope allow |
| 05 | Roughness variation | noise `roughnessMap`: oily here, dull there |
| 06 | Water refraction | MeshPhysicalMaterial transmission 0.75, IOR 1.33, over a visible riverbed with stones |
| 07 | Practical lights | emissive windows / diyas + PointLights with a slight flicker |
| 08 | Volumetric smoke / steam | soft sprite puffs rising from chimneys, havan kund, the train, etc. |
| 09 | Miniature depth of field | BokehPass, focus = distance to the hero object |
| 10 | Bloom + colour grade | UnrealBloomPass (strength ≤ 0.5, threshold 0.9) + teal/amber grade + vignette |

## Text on screen (Hindi)
- Brand "कथा और रहस्य" at the top, small, gold (Yatra One).
- Hook in the first 2 s: white Rozha One line plus a gold italic Yatra line, on dark glass pills.
- Info cards: dark frosted glass top-right; a small `01 / 10` counter, a white word plus a gold italic word, one small parameter or fact line, and a progress bar.
- Hand-written arrow notes with a red circle that draws itself, for the "look here" moments.
- CTA in the last 2 s. Keep everything inside x 60–1020, y 140–1560.
- Fonts come from `fonts/`: Rozha One, Yatra One, Noto Sans Devanagari.

## How a video is made
1. **Story → scenes.** Split the narration (or script) into scenes of 6–12 s. Each scene = one diorama set (reuse the kit: `house()`, temple, trees, stones, lamps, river) + a camera move + 1 card or note.
2. **Build:** copy `diorama.html` to `projects/<slug>/scene_XX.html`. Change the set and the `LAYERS`/cards timeline. For story videos, replace the "10 layers" cards with story captions (the same card design).
3. **Preview:** `node .agents/skills/reel-animation-styles/scripts/render.mjs <html> out.mp4 --preview 1,5,10`. Look at the stills: framing, nothing floating, text not touching objects, bloom not blowing out.
4. **Render** each scene, then join with ffmpeg (0.4 s crossfades), and add narration + music + SFX (`cwa/audiofx.py`).
5. **Reels:** the same scenes cropped to the best 20–35 s. Thumbnail = the sharpest still with the Hindi hook (`cwa/thumbs_9x16.py`, `cwa/thumbs_16x9.py`).

## Speed (be honest with the user)
- Cloud container (2 CPU, no GPU, SwiftShader): about **5 s per frame** at 1080×1920. A 30 s reel ≈ 75 min, so a 10-min video is not practical there.
- Use `--q 0.667` (3D at 720p, text stays 1080p): about **2 s per frame** in the cloud, so a 22 s reel ≈ 20 min.
- On the user's Mac (Apple GPU), the same page renders in about 0.1–0.3 s per frame. Render long videos there: `npm i playwright three` then the same command.

## Do not
- No copyrighted characters or logos. Gods and historical figures are tiny, respectful figurines, never caricatures.
- No heavy grading over real footage (this style is fully 3D, so it does not apply to user clips).
- Do not let bloom wash out the frame: check the last 3 s of every render.
