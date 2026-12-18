# Motion Graphics Styles Catalog (کاتالوگ سبک‌های موشن‌گرافی)

Present these styles with their real-world examples during **Step 0 (Intake)** so the user can pick a primary style or combine two (e.g., *Claymation + Kinetic Typography*).

---

## 1. Claymation / Tactile Stop-Motion (خمیری و استاپ‌موشن)
- **Visual Feel**: Handmade plasticine/clay look, subtle thumbprints, subsurface scattering, soft studio key light, miniature set depth of field.
- **Examples**: Aardman (*Wallace & Gromit*, *Shaun the Sheep*), Laika (*Kubo*, *Coraline*), modern tactile brand reels.
- **Technical Spec**: `24fps` container with `12fps` stepped ("on-twos") motion; Blender Cycles with Subsurface Scattering (SSS) + procedural noise bump; `Stop Motion Animator` add-on.
- **Typography**: Rounded, warm, slightly organic display fonts (`Arad`, `Ario Dots 1`, `Peyda`).
- **Best For**: Storytelling, memorable brand mascots, warm explainers, playful ads.

## 2. 3D Stylized Matte / Toybox PBR (سه‌بعدی استایلایزد و متریال مَت)
- **Visual Feel**: Clean, rounded geometric 3D objects, matte ceramic/rubber/anodized-metal shaders, soft global illumination, crisp studio shadows.
- **Examples**: Apple hardware product films, Pixar *SparkShorts*, Kurzgesagt 3D segments.
- **Technical Spec**: `30fps` or `60fps`; Blender Cycles with Principled BSDF, area lights + HDRI, smooth spring easing.
- **Typography**: Clean geometric sans-serif (`Vazirmatn`, `IRANSansX`, `Inter`).
- **Best For**: Tech products, SaaS launches, fintech, UI-in-3D explainers.

## 3. Kinetic Typography & Swiss Grid (تایپوگرافی جنبشی و گرید سوئیسی)
- **Visual Feel**: High-contrast, bold typography as the hero, strict grid alignment, rhythmic cuts synced to voiceover or beat, minimal decoration.
- **Examples**: Saul Bass title sequences, Apple "Don't Blink" keynotes, IBM design films.
- **Technical Spec**: `30fps` or `60fps`; HarfBuzz/FreeType shaped glyphs, crisp `cubic-bezier` / snappy overshoot curves, high-contrast 2–3 color palette.
- **Typography**: Heavy display + light body contrast (`Arad Black` + `Vazirmatn Light`, `Space Grotesk`).
- **Best For**: Manifesto videos, rapid-fire promos, quote/hook reels, event openers.

## 4. 2.5D Paper Cutout / Diorama (کاغذی و دیورامای چندلایه)
- **Visual Feel**: Multi-layered paper/cardboard planes separated in Z-space, real drop shadows cast between layers, parallax camera drift, subtle paper fiber texture.
- **Examples**: *Tearaway*, *Klaus* / *Spider-Verse* layered craft, editorial storytelling reels.
- **Technical Spec**: `24fps`; ImageGen layered PNG cutouts arranged in Blender 3D space with orthographic/telephoto camera and directional key light.
- **Typography**: Textured serif or playful humanist sans (`Peyda`, `Ario Dots 1`).
- **Best For**: Cultural stories, children's content, historical/educational narratives.

## 5. Flat Vector / Mid-Century Modern (وکتور فلت و مدرن)
- **Visual Feel**: Crisp 2D geometric shapes, bold solid palettes, expressive squash-and-stretch, clean outlines or lineless silhouettes.
- **Examples**: Kurzgesagt (*In a Nutshell*), UPA animations, Google Material Motion, Slack/Notion explainers.
- **Technical Spec**: `30fps` or `60fps`; Python/Pillow/SVG or Blender 2D/Grease Pencil with Emission shaders, snappy easing.
- **Typography**: Geometric sans (`Estedad`, `Vazirmatn`, `Plus Jakarta Sans`).
- **Best For**: Educational explainers, startup pitches, data-driven stories.

## 6. Editorial Collage & Mixed Media (کلاژ ادیتوریال و میکس‌مدیا)
- **Visual Feel**: Cutout photographs, newspaper/halftone textures, hand-drawn scribbles, tape/torn-paper edges, rapid stop-motion texture swaps (boiling lines).
- **Examples**: Vox *Borders* & *Atlas*, NYT Opinion videos, music/culture documentaries.
- **Technical Spec**: `24fps` with `6–12fps` texture/scribble boil; ImageGen collage elements + Pillow compositing + Blender camera plane.
- **Typography**: Editorial serif + condensed mono/sans (`Vazirmatn` + monospace accents).
- **Best For**: Journalism, essays, documentaries, social commentary.

## 7. Liquid / Organic 3D & Glassmorphism (شیشه‌ای و سه‌بعدی ارگانیک)
- **Visual Feel**: Refractive glass, iridescent gradients, smooth metaballs/fluid simulations, dark-mode studio lighting with rim lights.
- **Examples**: Apple VisionOS reveals, Stripe/Linear product teasers, luxury beauty/tech ads.
- **Technical Spec**: `60fps`; Blender Cycles with Transmission/IOR shaders, caustics/denoising, smooth camera orbits.
- **Typography**: Ultra-clean thin/medium sans (`Inter`, `IRANSansX`, `SF Pro` style).
- **Best For**: AI/SaaS launches, luxury brands, futuristic UI showcases.

## 8. Isometric Technical / Architectural (ایزومتریک فنی و معماری)
- **Visual Feel**: 30° isometric projection, clean modular blocks assembling like Lego/architecture, glowing data paths, precise mechanical motion.
- **Examples**: Stripe infrastructure diagrams, Airbnb/Uber engineering explainers, smart-city promos.
- **Technical Spec**: `30fps` or `60fps`; Blender Orthographic camera at isometric angle (X: 54.736°, Z: 45°), staggered modular builds.
- **Typography**: Technical/monospaced + clean geometric (`Vazirmatn`, `JetBrains Mono`).
- **Best For**: Architecture, logistics, cloud/DevOps, B2B SaaS.

## 9. Cel-Shaded / Anime-Inspired Sakuga (سل‌شید و الهام از انیمه)
- **Visual Feel**: Hand-painted backgrounds, sharp 2-tone/3-tone cel shadows on 3D/2D characters, dramatic camera angles, speed lines, impact frames.
- **Examples**: Studio Ghibli pacing, *Arcane* painterly hybrid, *Spider-Verse* stylized shaders.
- **Technical Spec**: `24fps` (variable on-ones for action, on-twos/threes for holds); Blender Toon/Shader-to-RGB nodes + Grease Pencil outlines.
- **Typography**: Expressive brush or sharp modern display.
- **Best For**: Gaming, entertainment, dramatic brand stories, music videos.

## 10. Retro CRT / Analog Synth & Pixel Motion (رترو و آنالوگ)
- **Visual Feel**: Scanlines, chromatic aberration, phosphor glow, dithering, bold 80s/90s synthwave or 16-bit pixel grids.
- **Examples**: Teenage Engineering promos, *Stranger Things* title vibes, indie game trailers.
- **Technical Spec**: `24fps` or `30fps`; pixel-snapped transforms + FFmpeg/compositor CRT & grain pass.
- **Typography**: Pixel/bitmap or retro condensed display.
- **Best For**: Music, gaming, nostalgia campaigns, developer tools.
