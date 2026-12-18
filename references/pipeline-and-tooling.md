# Pipeline & Cross-Platform Tooling Reference

## 1. Cross-Platform Blender Cycles GPU Setup

Never hardcode `METAL` or `CUDA`. Use this auto-detection pattern in Blender Python (`bpy`) scripts so the skill works seamlessly on Windows, macOS, and Linux:

```python
import platform
import bpy

def configure_cycles_device(scene, samples=64):
    scene.render.engine = 'CYCLES'
    scene.cycles.samples = samples
    scene.cycles.use_denoising = True

    prefs = bpy.context.preferences.addons['cycles'].preferences
    system = platform.system()

    # Priority order per OS
    if system == 'Darwin':
        backends = ['METAL', 'NONE']
    else:
        backends = ['OPTIX', 'CUDA', 'HIP', 'ONEAPI', 'NONE']

    selected = 'NONE'
    for backend in backends:
        try:
            prefs.compute_device_type = backend
            prefs.get_devices()
            gpu_devices = [d for d in prefs.devices if d.type != 'CPU']
            if backend != 'NONE' and gpu_devices:
                for d in prefs.devices:
                    d.use = (d.type != 'CPU')
                selected = backend
                break
        except Exception:
            continue

    scene.cycles.device = 'GPU' if selected != 'NONE' else 'CPU'
    print(f"[Cycles] OS={system}, Backend={selected}, Device={scene.cycles.device}")
```

---

## 2. Duration & Beat Budget Calculator

Use these baselines when planning Stage 1 (Script) and Stage 2 (Storyboard):

| Target Duration | Words (Persian / English) | Shot Count | Frames @ 24fps | Frames @ 30fps |
| :--- | :--- | :--- | :--- | :--- |
| **15s** (Reel / Hook) | ~30–38 words | 3–5 shots | 360 | 450 |
| **30s** (Ad / Teaser) | ~65–75 words | 5–8 shots | 720 | 900 |
| **60s** (Explainer) | ~130–150 words | 8–14 shots | 1440 | 1800 |
| **90s** (Story) | ~200–225 words | 14–20 shots | 2160 | 2700 |

---

## 3. ImageGen Prompt Templates (Stage 3)

Always output prompts in English for maximum ImageGen accuracy, tailored to the chosen style.

### A. Environment / Set Prompt
> **Template**:
> `[Style keywords, e.g., Handmade claymation miniature set / Stylized 3D diorama], [subject & scene description], [lighting: soft studio key light, warm rim light, subtle ambient occlusion], [camera: 50mm lens, shallow depth of field, eye-level framing], [color palette], tactile imperfections, no text, no watermark --ar [16:9 or 9:16]`

### B. Isolated Element / Character / Prop (For PNG Cutout)
> **Template**:
> `Single isolated [character/prop description] in [style, e.g., matte plasticine clay with subtle thumbprint texture], centered full-body view, neutral front-three-quarter angle, soft even studio lighting, isolated on a pure solid flat #00FF00 (or #FFFFFF) background, sharp edges, no cast shadows on background, no text`

### C. Seamless Material / Texture Swatch
> **Template**:
> `Top-down flat seamless tileable texture of [material: soft sculpted clay with subtle fingerprints / matte watercolor paper / brushed anodized aluminum], even diffused lighting, no harsh shadows, high micro-detail, 4k material study`

---

## 4. Persian Typography & Font Checklist (Stage 7)

1. **Shaping Engine**: Use `PIL.ImageFont.truetype(..., layout_engine=ImageFont.Layout.RAQM)` (requires `libraqm` + `HarfBuzz` + `FriBidi`) or render text via `harfbuzz`/`uharfbuzz` + `freetype-py` / Blender Text objects with shaped paths / Chromium headless SVG-to-PNG.
2. **Font Priority**:
   - Primary project fonts: `Ario Dots 1`, `Arad`
   - Verified fallbacks: `Vazirmatn`, `Peyda`, `IRANSansX`, `Estedad`
3. **Never ship** text without visually inspecting a rendered frame to confirm:
   - Right-to-left word order is intact
   - Letters are properly connected (no isolated glyphs)
   - Diacritics/dots align cleanly

---

## 5. FFmpeg & FFprobe Verification (Stage 8)

### Standard High-Compatibility MP4 Encode
```bash
ffmpeg -y -framerate 24 -i frames/frame_%04d.png -i audio/master_mix.wav \
  -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p \
  -c:a aac -b:a 192k -ar 48000 -shortest output/final_video.mp4
```

### Technical QA Check
```bash
ffprobe -v error -show_entries format=duration,size,bit_rate \
  -show_entries stream=codec_name,width,height,r_frame_rate,pix_fmt,sample_rate \
  -of json output/final_video.mp4
```
Verify:
- `pix_fmt == "yuv420p"` (ensures playback on mobile, WhatsApp, Telegram, Instagram, Windows, macOS)
- `duration` matches target duration within ±0.2s
- Audio `sample_rate == 48000`
