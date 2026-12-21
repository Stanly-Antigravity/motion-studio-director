# Audio Design & Studio Quality Reference

Silent videos feel unfinished. Every video produced by this skill must include a **deliberate 3-layer soundscape** and pass **Look-Dev & Render Quality Presets**.

---

## 1. Quality & Look-Dev Presets

Ask the user to pick a preset in **Step 0** (default to **`High`** for final delivery, **`Draft`** for fast previews):

| Preset | Resolution | Cycles Samples | Denoise | Lighting & Camera | FFmpeg CRF | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Draft** | 540p / 720p | `32` | On | Basic 3-point light, fast preview | `24` | Blocking, timing & contact sheet review |
| **High** *(Default)* | 1080p (`1080×1920` / `1920×1080`) | `128` | On (`OPTIX`/`OIDN`) | 3-point + soft HDRI, DoF `f/2.8–f/4`, SSS + Roughness/Bump | `18` | Reels, YouTube, client deliveries |
| **Studio** | 1080p–4K | `256` | On (`OPTIX`/`OIDN`) | Full look-dev, rim accents, subtle glare/bloom, micro-displacement | `16` | Flagship ads, launches, hero films |

### Pre-Render Look-Dev Checklist (Required Before Full Render)
Always render **3–6 key still frames (Contact Sheet)** and inspect them before rendering the full sequence:
- [ ] **3-Point Lighting + HDRI**: Warm/cool key-to-fill contrast and a crisp rim light separating the subject from the background.
- [ ] **No Sterile CG Surfaces**: Add `Roughness Map` variation, `Bump/Normal` grain (fingerprints for clay, fibers for paper, subtle brushing for metal), and `Subsurface Scattering (SSS)` for matte/organic materials.
- [ ] **Physical Lens & DoF**: Use `50mm–85mm` focal lengths with subtle Depth of Field so miniatures/scenes feel cinematic and tangible.
- [ ] **Safe Areas & Readability**: Subject silhouette reads clearly, Persian text has strong contrast against its background, and no elements are clipped.

---

## 2. Mandatory 3-Layer Sound Architecture

Never output a silent MP4 or voiceover-only MP4. Build all three layers into `audio/master_mix.wav` (48kHz, stereo):

### Layer 1: Ambient Bed / Room Tone (`-28 dB` to `-22 dB`)
Continuous subtle atmosphere that brings the visual world to life:
- **Clay / Stop-Motion / Paper**: Warm room tone, faint wooden tabletop/workshop texture, subtle breeze.
- **Tech / Glass / 3D Product**: Soft airy low-end pad, subtle harmonic hum.
- **Editorial / Documentary**: Soft vinyl/tape hiss, distant city/room ambience.

### Layer 2: Background Music Bed (`-18 dB` to `-14 dB` under voiceover; `-10 dB` to `-12 dB` without voiceover)
- Match tempo & mood to the chosen style (e.g., playful acoustic/marimba for claymation, minimal electronic/ambient pulse for tech, driving rhythmic beat for kinetic typography).
- **Always duck the music** whenever narration speaks (via sidechain compression or smooth volume automation).
- If no external music track is supplied, synthesize a tasteful, non-harsh ambient/rhythmic bed using `NumPy`/`SciPy` (warm filtered chords + soft pulse aligned to the project BPM) and document how the user can swap in their own licensed track.

### Layer 3: Event-Synced SFX Cue Sheet (`-12 dB` to `-6 dB`)
Tie subtle foley/SFX directly to timeline timestamps (frame-accurate):

| Visual Event | Suggested Sound | Relative Gain |
| :--- | :--- | :--- |
| Object pops / scales in | Soft pitched pop / plop | `-10 dB` |
| Camera whip / fast slide | Filtered air whoosh | `-11 dB` |
| Clay / rubber squash & bounce | Soft low-mid squish / dull thump | `-9 dB` |
| Paper cutout flip / fold | Crisp short noise rustle | `-10 dB` |
| Title / UI click / lock-in | Subtle tactile click or soft chime | `-11 dB` |
| Scene climax / reveal | Short riser leading into warm soft impact | `-7 dB` |

When no external SFX files exist, generate clean procedural WAV cues with `NumPy`/`SciPy` (envelope-shaped sine sweeps, band-pass filtered noise bursts, soft harmonics) and mix them at exact frame timestamps.

---

## 3. FFmpeg Audio Ducking & Mastering

Example command to duck background music under narration and master to **`-14 LUFS`** (safe for Instagram, YouTube, Telegram, and mobile):

```bash
ffmpeg -y \
  -i audio/narration.wav \
  -i audio/music_bed.wav \
  -i audio/sfx_and_ambience.wav \
  -filter_complex "\
    [1:a]volume=0.35[music_pre];\
    [music_pre][0:a]sidechaincompress=threshold=0.05:ratio=6:attack=40:release=350[music_duck];\
    [0:a]volume=1.0[vo];\
    [2:a]volume=0.85[sfx];\
    [vo][music_duck][sfx]amix=inputs=3:duration=longest:dropout_transition=2,\
    loudnorm=I=-14:TP=-1.5:LRA=11[out]" \
  -map "[out]" -ar 48000 -c:a pcm_s16le audio/master_mix.wav
```

*(If there is no narration track, mix `music_bed.wav` + `sfx_and_ambience.wav` directly and run `loudnorm=I=-14:TP=-1.5:LRA=11`.)*
