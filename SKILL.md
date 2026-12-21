---
name: motion-studio-director
description: >-
  End-to-end art direction and production pipeline for 3D, claymation, stop-motion,
  and 2D/kinetic motion graphics videos with Persian and English typography. Use when
  the user wants to design, direct, script, generate ImageGen prompts, model/rig in
  Blender, animate (stop-motion or physics), render with Blender Cycles (cross-platform
  GPU: CUDA/OptiX/HIP/Metal/CPU), composite Persian text (HarfBuzz/FreeType), or export
  and verify MP4 videos via FFmpeg/FFprobe.
---

# Motion Studio Director

A cross-platform, 8-stage art direction and production skill for creating tactile 3D, claymation, stop-motion, and multi-style motion graphics videos.

## Step 0: Interactive Intake & Environment Check

Before writing any production code or scripts, always align with the user on three things:

1. **Style Selection**: Show the user a concise summary of styles from [the Styles Catalog](./references/styles-catalog.md) (with concrete examples) and ask them to pick one primary style (or a hybrid).
2. **Duration, Pacing & Quality Preset**: Ask the user to choose:
   - **Duration**: **15s** (Reel/Hook — 3–5 shots), **30s** (Ad/Teaser — 5–8 shots), **60s** (Explainer — 8–14 shots), **90s+** (Story — 14+ shots), or **Custom** seconds.
   - **FPS**: `12fps` (on-twos stop-motion), `24fps` (cinema), `30fps` (standard), or `60fps` (smooth).
   - **Quality Preset** (see [Audio & Quality](./references/audio-and-quality.md)): `Draft` (fast preview), `High` (default 1080p, 128 samples, CRF 18), or `Studio` (1080p–4K, 256 samples, CRF 16).
   - **Audio Mood**: Confirm background music/ambience style (never produce silent videos).
3. **Cross-Platform Environment Check**: Detect the host OS and installed tools (`blender`, `python`, `ffmpeg`, `ffprobe`, `edge-tts`) without assuming macOS/Apple Metal. Configure rendering backends dynamically (Windows/Linux: `OPTIX`/`CUDA`/`HIP`/`CPU`; macOS: `METAL`/`CPU`) as detailed in [Pipeline & Tooling](./references/pipeline-and-tooling.md).

---

## Art Direction Foundation

Every project must follow the unified directing framework in [Art Direction Systems](./references/art-direction-systems.md), combining:
- **Disney's 12 Principles** (anticipation, squash & stretch, follow-through, staging)
- **Aardman / Laika Tactile Craft** (on-twos stepped timing, subtle imperfections, physical scale)
- **Swiss / Bauhaus Grid** (visual hierarchy, strict alignment, intentional negative space)
- **Japanese *Ma* (間)** (breathing room, tension-and-release rhythm)
- **Saul Bass Continuity** ("One Camera" rule — motifs carry across cuts; never build a disconnected slideshow)
- **Persian RTL & Typographic Balance** (proper HarfBuzz shaping, zero broken/disconnected glyphs)

---

## The 8-Stage Production Pipeline

Follow these stages in order. Never skip directly to rendering without an approved storyboard and duration budget.

### Stage 1: Script & Narration
- Write a tight, time-boxed script matched to the user's chosen duration (~2.0–2.5 Persian words/sec or ~2.5 English words/sec).
- If narration is needed, generate or prepare voiceover using **Edge TTS** (e.g., `fa-IR-FaridNeural` / `fa-IR-DilaraNeural`) or user-supplied audio, and measure exact audio duration with `ffprobe` before locking shot timings.

### Stage 2: Storyboard & Shot Planning
- Break the script into a **Beat Sheet** with exact timestamps (`start_sec`, `end_sec`, `duration_frames`).
- Define camera movement, focal point, lighting mood, and **transition continuity** (what visual element carries from Shot N into Shot N+1).

### Stage 3: ImageGen Artwork & Material Studies (Prompt-First)
- **Always provide structured, copy-pasteable ImageGen prompts** to the user so they can generate assets in their preferred image tool (ChatGPT ImageGen, Midjourney, Flux, etc.), unless they explicitly ask you to run a local/built-in generator.
- Split prompts into three clear categories (templates in [Pipeline & Tooling](./references/pipeline-and-tooling.md)):
  1. **Environment / Set References** (shot-by-shot lighting, mood, camera angle)
  2. **Isolated Elements / Props / Characters** (clean, uncropped, solid/neutral background for easy PNG cutout)
  3. **Material & Clay Texture Swatches** (seamless clay, fingerprints, matte plaster, fabric, paper grain)
- Wait for the user's generated images (or stage them in the project `assets/` folder) before building 3D scenes that depend on them.

### Stage 4: 3D Modelling & Character Rigging
- Automate scene assembly in **Blender** via Python (`bpy`) scripts:
  - Build or import character geometry, armatures/rigs, and environment props.
  - Apply procedural + ImageGen-derived PBR textures (subsurface scattering for clay, roughness variation, bump/normal maps).
  - Set up physical camera rigs (focal length, depth of field, safe areas).

### Stage 5: Physics & Stop-Motion Animation
- Choose motion engine based on the selected style:
  - **Stop-Motion / Clay**: Use stepped keyframe interpolation (`CONSTANT` or `Stop Motion Animator` workflow) at 12fps / on-twos within a 24fps timeline.
  - **Physics / Procedural Motion**: Use **NumPy / SciPy** for spring physics, easing, and audio-reactive curves, or a **Custom C++ Renderer** when custom deformation/physics simulation is required.

### Stage 6: Cross-Platform Rendering & Look-Dev QA
- Default to **Blender Cycles** for physically based lighting and rich material shading (`3-point lighting + soft HDRI`, `SSS` for clay/organic surfaces, `Roughness/Bump` micro-imperfections, `50–85mm` lens with subtle `Depth of Field`).
- **Mandatory Contact Sheet Check**: Render and inspect 3–6 key still frames *before* rendering the full sequence to catch lighting, framing, or material issues early.
- Auto-configure the compute device for the user's OS (NVIDIA `OPTIX`/`CUDA`, AMD `HIP`, Apple `METAL`, or `CPU` fallback) and apply the chosen preset's samples/denoising — see [Pipeline & Tooling](./references/pipeline-and-tooling.md) and [Audio & Quality](./references/audio-and-quality.md).
- Optionally hand off timelines or overlays to **HyperFrames** or custom GPU shaders when part of the project stack.

### Stage 7: Typography, 3-Layer Sound Design & Compositing
- **Persian Typography**: Render all Persian/Arabic-script text using **HarfBuzz + FreeType** (via Pillow/`raqm` or dedicated shaping) so ligatures, dots, and RTL order are 100% intact. Never reverse strings manually or use unshaped Pillow `text()`.
- **Fonts**: Use `Ario Dots 1` and `Arad` when available, or curated high-craft alternatives (`Vazirmatn`, `Peyda`, `IRANSansX`, `Estedad` for Persian; `Inter`, `Space Grotesk`, `Syne` for Latin).
- **Mandatory 3-Layer Audio Design** (never ship silent or narration-only videos — see [Audio & Quality](./references/audio-and-quality.md)):
  1. **Ambient Bed / Room Tone** matching the scene's physical world.
  2. **Background Music Bed** matched to style/BPM and ducked under narration.
  3. **Event-Synced SFX Cue Sheet** (pops, whooshes, clay squishes, paper rustles, tactile clicks, impacts — supplied or procedurally synthesized via `NumPy`/`SciPy` at exact frame timestamps).
- **Mastering & Compositing**: Layer PNG cutouts, rendered passes, subtitles/titles, and mix audio to **`-14 LUFS`** (`48kHz` stereo) before final encode.

### Stage 8: FFmpeg Export & Quality Checks
- Assemble frames and mixed audio with **FFmpeg** (`libx264`, `-pix_fmt yuv420p`, 48kHz AAC audio).
- Run **FFprobe** verification to confirm:
  - Exact target duration and FPS match
  - Valid video/audio streams with zero dropped/corrupt frames
  - Safe audio loudness (no clipping)
- Deliver a brief visual/technical summary and path to the final MP4.
