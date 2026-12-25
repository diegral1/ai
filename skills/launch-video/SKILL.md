---
name: launch-video
description: Direct, build, score, voice, and render high-craft 16:9 software launch videos completely free ($0, local) using deterministic WebGL2 + Canvas2D + CSS3/SVG, Playwright Chromium Vulkan, FFmpeg, local neural TTS (Qwen3-TTS), and beat-locked Python DSP audio. Use when asked to create a launch film, product promo video, trailer, or motion-graphics showcase.
---

# High-Craft Launch Videos ($0 Local Pipeline)

Build cinema-grade, beat-locked software launch videos that feel intentionally directed (Anomaly Bloodshot / JOYCO / Apple keynote bar) — never AI video slop, never template slides, never cluttered UI badges.

## 1. Architecture (Deterministic Code-to-Video)

Prefer a lightweight deterministic web composition (`window.seek(t)`) over heavy boilerplates — it gives the exact architecture of Remotion / HyperFrames with zero drift and ~3 min 1080p60 renders:

- **Layer 0 — WebGL2 GLSL (`shader.js`):** Raymarched hero moments (liquid drops, ripples, optical warps), continuous volumetric studio backdrop, subtle floor reflections, chromatic burst, film grain (prevents 8-bit dark banding).
- **Layer 1 — DOM / CSS3 / SVG (`index.html`, `styles.css`):** Razor-sharp typography, real product screenshots/clips inside rim-lit bezels, data visualizations, clean vector logos.
- **Layer 2 — Canvas2D FX (`fx.js`):** Seeded deterministic lightning bolts (4-pass additive glow), particle systems, shock rings, hairline fracture seams.
- **Choreographer (`film.js`):** Pure function `window.seek(t)` driven exclusively by `t` (`frame / fps`). Zero `requestAnimationFrame` drift, zero unseeded `Math.random()`.
- **Config (`data.json`, `timeline.json`):** Single source of truth for editable stats, media paths, palette, BPM, exact event timestamps, and VO lines.
- **Renderer (`render.mjs`):** Ephemeral static HTTP server + `playwright-core` reusing local Chromium on **hardware Vulkan GPU**:
  ```
  --enable-webgl --ignore-gpu-blocklist --use-gl=angle --use-angle=vulkan --enable-features=Vulkan
  ```
  Pipe JPEG `q96` screenshots straight into `ffmpeg` stdin (`libx264 -crf 15 -pix_fmt yuv420p -movflags +faststart`) — ~17× faster than SwiftShader and zero intermediate disk bloat. Return `204` for `/favicon.ico` so browser errors stay at zero.

## 2. Beat Math & Pacing

Lock BPM so **frames per beat and frames per bar are exact integers** at 60 fps:
- **`144 BPM` @ 60 fps:** `25 frames/beat`, `100 frames/bar` exact (`18 bars = 1800 frames = 30.000s`).
- **One continuous world, not slides:** Share one disciplined palette (obsidian black + 1 signature accent + bone off-white), one lighting direction, and one spatial anchor motif (e.g., a thin glowing horizon line) across every scene.
- **Bookend callbacks:** Reuse opening visual physics in the finale transition (e.g., opening liquid drop → progress dot detaching, rising, and slamming the same studio floor).
- **Accelerating feature montages:** Ramp duration *down* across consecutive features (e.g., `1.50 → 1.35 → 1.20 → 1.00 → 0.90 → 0.78 → 0.72s`) with crisp accent transitions on each cut.
- **Data comparisons:** Avoid gimmicky explosions or clutter. Show proportion visually first (e.g., a crisp cell grid draining `336 → 257 → 3` cells) and zoom straight into the winning unit as a portal into the next scene.
- **End cards:** Launch logo/wordmark on an impulse matching the soundtrack drop, surround with subtle depth-layered floating motion, show **only the clean URL** — drop platform/OS/license clutter unless explicitly requested.

## 3. Hard Anti-Slop Visual Rules

- **One hero, minimal text:** One focal element per frame. Strip ALL micro-labels, tracked-out ALL-CAPS eyebrows, version tags, placeholder footnotes, format/FPS footers, and decorative pills.
- **Typography:** Pair 1 editorial display serif (regular + *italic* accent words, e.g., `Instrument Serif`) with 1 crisp mono (`Geist Mono`) for tabular numbers and URLs. Use glow sparingly as optical bloom, never illegible blur.
- **Never fake glass shatters with opaque dark polygons on bright backgrounds.** When shattering to black, dim the *entire* glowing world smoothly while delicate additive crack seams cool into darkness — give closing animations ≥ 1.2–1.6s to breathe.
- **No cliché space/galaxy/vortex fillers** unless the product is literally about space. Tie every transition back to the product or opening motif.
- **Shader hygiene:** Avoid `fwidth()` inside non-uniform `if` branches (use analytic `smoothstep` widths). For polar noise, use `(cos(a), sin(a))` — never raw `atan(y, x)` which creates a hard seam.
- **Keep real product UI bright enough to read** (`brightness(1.08–1.14)`) with subtle palette grading and rim light so it integrates natively without turning murky.

## 4. Audio Pipeline ($0, Local, Human-Sounding)

### Voiceover
- **Primary:** Local **`Qwen3-TTS`** (`Apache 2.0`, `qwen-tts`):
  - **With working CUDA (8 GB VRAM):** `Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign` to design one consistent narrator reference, then `1.7B-Base` clone across all lines.
  - **CPU fallback:** `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice` (`speaker="Ryan"`, concise energetic `instruct`).
- **Offline lightweight fallback:** `kokoro-onnx` (only if un-pitched — never DSP pitch-shift).
- **Avoid robotic artifacts:**
  - **Never** apply `rubberband` pitch-shifting, SSML pitch hacks, or metallic comb reverb to neural TTS.
  - Use dry close-mic broadcast EQ only: `highpass=75`, gentle warm lift `135 Hz (+1.8 dB)`, mud cut `360 Hz (-1.4 dB)`, presence `3.4 kHz (+1.8 dB)`, gentle compression (`ratio 2.3`), silence trim, and clean `alimiter`.
  - Keep tempo fitting (`atempo`) mild; rewrite lines shorter before pushing speed hard.

### Score, SFX & Mastering (`compose.py`)
- Synthesize beat-exact score (`numpy`/`scipy`, 48 kHz stereo) locked directly to `timeline.json["events"]`, layered with any authentic bundled product SFX (`click.wav`, `typing.wav`).
- **Sidechain duck** music and high SFX ~6 dB smoothly under the VO envelope; mono-sum sub-bass below `110 Hz`.
- Keep closing SFX **restrained and un-clipped** — leave headroom before limiting (`peak ≤ -1 dBFS`), then run two-pass FFmpeg `loudnorm` (`I=-14:TP=-1.2:LRA=10`).
- **Never trust numbers alone — always listen to the full `audio_master.wav`.** Regenerate any single line with humming, throat-clears, awkward sighs, or tight collisions before rendering video.

## 5. Mandatory Verification Loop

1. **Stills first (`--stills`):** Render ~20 keyframe PNGs across every major beat + 2 contact sheets (~20s on Vulkan). Inspect every frame visually for framing, readability, seams, overlap, and pacing flaws.
2. **Audio check:** Listen end-to-end to `audio_master.wav` to confirm natural human cadence, zero TTS glitches, clean transitions, and un-clipped impacts.
3. **Master (`--master`):** Only after stills and audio pass, render full `1920×1080 @ 60 fps` (`CRF 15`) plus a share-ready web copy (`CRF 22`, `faststart`) and optional silent autoplay copy (`-an -c:v copy`).
4. **Spot-check encoded MP4:** Extract keyframes directly from the final MP4 and run `ffprobe` to verify exact duration, `1920×1080`, `60 fps`, `yuv420p`, and `48 kHz` stereo AAC.
5. **Never touch unrelated repo files.** Put all project tooling in a clean `launch-video/` folder with its own `.gitignore` (ignoring `node_modules/`, `.venv*`, models, `out/`), commit only the intended final deliverables, and keep `data.json` ready for easy stat/clip swaps.
