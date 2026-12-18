# Motion Studio Director 🎬✨

An end-to-end AI Agent Skill for directing and producing **3D, Claymation, Stop-Motion, and 2D/Kinetic Motion Graphics** videos with **Persian (RTL) & English typography**, cross-platform **Blender Cycles** rendering, **ImageGen prompt workflows**, and **FFmpeg/FFprobe** quality assurance.

---

## ✨ Features

- **Interactive Intake (Step 0)**:
  - **10+ Motion Graphics Styles** with real-world examples (Claymation, Stylized 3D PBR, Kinetic Typography, 2.5D Paper Cutout, Flat Vector, Editorial Collage, Liquid/Glass 3D, Isometric Technical, Cel-Shaded/Anime, Retro CRT).
  - **Flexible Duration & FPS**: 15s, 30s, 60s, 90s+, or custom seconds at 12fps (on-twos), 24fps, 30fps, or 60fps.
  - **Cross-Platform GPU Auto-Detection**: Works on Windows (`OPTIX`/`CUDA`/`HIP`), macOS (`METAL`), Linux, or `CPU` fallback.
- **Global Art Direction Systems**:
  - Synthesizes **Disney's 12 Principles**, **Aardman/Laika Tactile Craft**, **Swiss/Bauhaus Grids**, **Japanese *Ma* (間)**, **Saul Bass "One Camera" Continuity**, and **Persian RTL HarfBuzz Shaping**.
- **8-Stage Production Pipeline**:
  1. Script & Narration (`Edge TTS` / custom audio)
  2. Storyboard & Shot Planning
  3. ImageGen Artwork & Material Studies (Prompt-First templates)
  4. 3D Modelling & Character Rigging (`Blender` / `bpy`)
  5. Physics & Stop-Motion Animation (`Stop Motion Animator`, `NumPy`/`SciPy`, custom C++ renderer)
  6. Cross-Platform Rendering (`Blender Cycles` / `Apple Metal` / `HyperFrames`)
  7. Typography, Sound & Compositing (`HarfBuzz` + `FreeType`, `Pillow`, `Ario Dots 1` / `Arad`)
  8. `FFmpeg` Export & `FFprobe` Quality Verification

---

## 📦 Installation

### For Antigravity / `.agents` compatible agents

**Global installation** (available in all projects):
```bash
# macOS / Linux
git clone https://github.com/Stanly-Antigravity/motion-studio-director.git ~/.agents/skills/motion-studio-director

# Windows (PowerShell)
git clone https://github.com/Stanly-Antigravity/motion-studio-director.git "$env:USERPROFILE\.agents\skills\motion-studio-director"
```

**Workspace-only installation** (inside a specific project):
```bash
git clone https://github.com/Stanly-Antigravity/motion-studio-director.git .agents/skills/motion-studio-director
```

---

## فارسی (Persian Guide)

این اسکیل یک پایپ‌لاین کامل **۸ مرحله‌ای** برای کارگردانی و ساخت ویدیوهای موشن‌گرافی (سه‌بعدی خمیری، استاپ‌موشن، تایپوگرافی جنبشی و سبک‌های دیگر) با پشتیبانی از زبان و تایپوگرافی صحیح **فارسی (HarfBuzz/FreeType)** و سازگاری کامل با سیستم‌های **ویندوز، مک و لینوکس** است.

### نصب سریع (ویندوز - PowerShell):
```powershell
git clone https://github.com/Stanly-Antigravity/motion-studio-director.git "$env:USERPROFILE\.agents\skills\motion-studio-director"
```

---

## 📁 Structure

```text
motion-studio-director/
├── SKILL.md                          # Main 8-stage skill instructions
├── README.md                         # Documentation & installation guide
├── LICENSE                           # MIT License
└── references/
    ├── styles-catalog.md             # 10 motion graphics styles with examples
    ├── art-direction-systems.md      # 6 global art & animation direction systems
    └── pipeline-and-tooling.md       # Cycles GPU script, ImageGen prompts, FFmpeg QA
```

## 📄 License

MIT License — see [LICENSE](./LICENSE).
