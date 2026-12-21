# Motion Studio Director 🎬✨

An end-to-end AI Agent Skill for directing and producing **3D, Claymation, Stop-Motion, and 2D/Kinetic Motion Graphics** videos with **Persian (RTL) & English typography**, cross-platform **Blender Cycles** rendering, **ImageGen prompt workflows**, and **FFmpeg/FFprobe** quality assurance.

---

## ✨ Features

- **Interactive Intake (Step 0)**:
  - **10+ Motion Graphics Styles** with real-world examples (Claymation, Stylized 3D PBR, Kinetic Typography, 2.5D Paper Cutout, Flat Vector, Editorial Collage, Liquid/Glass 3D, Isometric Technical, Cel-Shaded/Anime, Retro CRT).
  - **Flexible Duration, FPS & Quality Presets**: 15s, 30s, 60s, 90s+, or custom seconds at 12/24/30/60fps; `Draft`, `High` (1080p, 128 samples, CRF 18), or `Studio` (1080p–4K, 256 samples, CRF 16).
  - **Mandatory 3-Layer Sound Design**: Ambient room tone + ducked background music + frame-synced SFX (`-14 LUFS` mastered — never silent).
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

## 🇮🇷 راهنمای کامل فارسی

اسکیل **Motion Studio Director** یک کارگردان و پایپ‌لاین تولید کامل **۸ مرحله‌ای** برای ساخت ویدیوهای موشن‌گرافی حرفه‌ای است. این اسکیل با **سیستم‌عامل‌های مختلف (ویندوز، مک و لینوکس)** سازگار است، تایپوگرافی **فارسی راست‌به‌چپ (RTL)** را بدون به‌هم‌ریختگی حروف (`HarfBuzz / FreeType`) مدیریت می‌کند و قبل از شروع تولید، به شما اجازه می‌دهد **سبک** و **مدت‌زمان** ویدیو را انتخاب کنید.

### 🎯 این اسکیل دقیقاً برای ساخت چه ویدیوهایی عالی است؟

| نوع ویدیو | مدت‌زمان پیشنهادی | سبک مناسب از کاتالوگ |
| :--- | :--- | :--- |
| **ریلز، شورتز و تیک‌تاک تبلیغاتی / ویروسی** | ۱۵ تا ۳۰ ثانیه | خمیری و استاپ‌موشن (Claymation)، تایپوگرافی جنبشی |
| **معرفی محصول، اپلیکیشن و استارتاپ (Launch Teaser)** | ۳۰ تا ۶۰ ثانیه | سه‌بعدی استایلایزد مَت، شیشه‌ای و ارگانیک (Glassmorphism) |
| **ویدیوهای آموزشی و توضیحی (Explainer)** | ۶۰ تا ۹۰ ثانیه | وکتور فلت (Kurzgesagt)، کاغذی ۲.۵ بعدی، ایزومتریک فنی |
| **مستند کوتاه، ژورنالیسم بصری و داستان‌سرایی** | ۶۰ ثانیه به بالا | کلاژ ادیتوریال (Vox)، خمیری و دیوراما |
| **کلیپ‌های برندینگ، معرفی لوگو و هوک‌های متنی** | ۱۰ تا ۳۰ ثانیه | تایپوگرافی جنبشی و گرید سوئیسی (Saul Bass) |
| **ویدیوهای گیمینگ، موسیقی و فضای نوستالژیک** | ۱۵ تا ۶۰ ثانیه | سل‌شید / انیمه، رترو CRT و پیکسلی |

### 🎨 ۱۰ سبک آماده قابل انتخاب (با مثال واقعی)
در ابتدای هر پروژه، اسکیل این سبک‌ها را با مثال‌های واقعی به شما پیشنهاد می‌دهد تا یکی را انتخاب کنید یا دو سبک را ترکیب کنید:
1. **خمیری و استاپ‌موشن** (مثل Aardman / *Shaun the Sheep* / Laika)
2. **سه‌بعدی استایلایزد و متریال مَت** (مثل تبلیغات سخت‌افزاری Apple و Pixar Shorts)
3. **تایپوگرافی جنبشی و گرید سوئیسی** (مثل تیتراژهای Saul Bass و IBM)
4. **کاغذی ۲.۵ بعدی و دیوراما** (مثل *Tearaway* و عمق چندلایه *Klaus*)
5. **وکتور فلت و مدرن** (مثل *Kurzgesagt* و موشن‌های Google/Notion)
6. **کلاژ ادیتوریال و میکس‌مدیا** (مثل *Vox Borders* و ویدیوهای NYT)
7. **شیشه‌ای و سه‌بعدی ارگانیک** (مثل معرفی‌های Apple VisionOS و Stripe)
8. **ایزومتریک فنی و معماری** (مثل دیاگرام‌های زیرساخت Stripe و پروژه‌های مهندسی)
9. **سل‌شید و الهام از انیمه** (مثل ریتم Studio Ghibli و ترکیب نقاشی‌گونه *Arcane*)
10. **رترو CRT و آنالوگ/پیکسلی** (مثل Teenage Engineering و فضای دهه ۸۰)

### 🧠 سیستم کارگردانی هنری (الهام از ۶ مکتب جهانی)
برای اینکه ویدیوها شبیه «اسلایدشوی هوش مصنوعی» نشوند، اسکیل بر اساس ۶ سیستم معتبر کارگردانی می‌کند:
- **۱۲ اصل انیمیشن دیزنی**: وزن، کشش و انقباض، انتظار (Anticipation) و دنباله‌روی حرکت.
- **متد استاپ‌موشن (Aardman / Laika)**: انیمیت دو-فریمی (`12fps` داخل تایم‌لاین `24fps`) و بافت‌های طبیعی دست‌ساز.
- **گرید سوئیسی و باهاوس**: ترازبندی دقیق، کنتراست تایپوگرافی و فضای منفی حساب‌شده.
- **مکث ژاپنی *Ma* (間)**: ریتم تنش و رهاسازی و مکث‌های کوتاه برای درک پیام.
- **قانون «یک دوربین» سال بس (Saul Bass)**: هر شات به شات بعدی متصل می‌شود و یک المان/حرکت بین صحنه‌ها منتقل می‌گردد.
- **هارمونی فارسی و RTL**: جهت خوانش راست‌به‌چپ و استفاده از فونت‌های استاندارد (`Ario Dots 1`, `Arad`, `Vazirmatn`, `Peyda`, `IRANSansX`, `Estedad`).

### ⚙️ پایپ‌لاین ۸ مرحله‌ای تولید
1. **سناریو و نریشن** (`Edge TTS` یا صدای ضبط‌شده شما)
2. **استوری‌بورد و زمان‌بندی شات‌ها** (دقیقاً مطابق زمان انتخابی: ۱۵، ۳۰، ۶۰، ۹۰ ثانیه یا زمان دلخواه)
3. **ارائه پرامت‌های ImageGen** (پرامپت آماده برای ساخت محیط، المان‌های PNG مجزا و تکسچر متریال‌ها در ابزار ساخت عکس دلخواه شما)
4. **مدل‌سازی سه‌بعدی و ریگ کاراکتر** (`Blender` / اسکریپت‌های `Python bpy`)
5. **فیزیک و انیمیشن استاپ‌موشن** (`Stop Motion Animator`، `NumPy`/`SciPy` و رندر اختصاصی C++ در صورت نیاز)
6. **رندر سازگار با سیستم شما** (`Blender Cycles` با تشخیص خودکار `OPTIX`/`CUDA` در ویندوز و لینوکس، `HIP` برای AMD، `METAL` در مک، یا `CPU`)
7. **تایپوگرافی فارسی، صداگذاری سه‌لایه (اجباری) و کامپوزیت** (اتمسفر پس‌زمینه + موزیک با Ducking زیر گویندگی + افکت‌های صوتی هماهنگ با حرکت و مسترینگ `-14 LUFS` + تایپوگرافی `HarfBuzz`)
8. **خروجی نهایی و کنترل کیفیت** (`FFmpeg` برای انکود MP4 سازگار با موبایل و شبکه‌های اجتماعی + بررسی فنی با `FFprobe`)

### 💻 نحوه نصب و استفاده
**نصب سراسری (ویندوز - PowerShell):**
```powershell
git clone https://github.com/Stanly-Antigravity/motion-studio-director.git "$env:USERPROFILE\.agents\skills\motion-studio-director"
```

**نصب سراسری (مک / لینوکس):**
```bash
git clone https://github.com/Stanly-Antigravity/motion-studio-director.git ~/.agents/skills/motion-studio-director
```

**نمونه پرامپت برای شروع کار بعد از نصب:**
> «با اسکیل `motion-studio-director` یک ویدیوی معرفی محصول ۳۰ ثانیه‌ای به زبان فارسی بساز. سبک خمیری/استاپ‌موشن می‌خواهم و اول پرامت‌های ImageGen را برایم آماده کن.»

---

## 📁 Structure

```text
motion-studio-director/
├── SKILL.md                          # Main 8-stage skill instructions
├── README.md                         # English & Persian documentation
├── LICENSE                           # MIT License
└── references/
    ├── styles-catalog.md             # 10 motion graphics styles with examples
    ├── art-direction-systems.md      # 6 global art & animation direction systems
    ├── pipeline-and-tooling.md       # Cycles GPU script, ImageGen prompts, FFmpeg QA
    └── audio-and-quality.md          # Draft/High/Studio presets & mandatory 3-layer sound design
```

## 📄 License

MIT License — see [LICENSE](./LICENSE).
