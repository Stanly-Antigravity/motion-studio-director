# Global Art & Animation Direction Systems

This skill synthesizes six proven global art and animation direction systems into concrete rules for every scene.

---

## 1. Disney's 12 Principles (Core Motion Grammar)
Apply these even in abstract, UI, or clay motion:
- **Squash & Stretch**: Preserve volume on impact/bounce (e.g., clay ball squashes 15% on Y, expands 8% on X/Z).
- **Anticipation**: Every major move is preceded by a small counter-move (3–6 frames) so the viewer's eye locks on.
- **Staging**: One unmistakable focal point per shot. Never let background motion compete with the hero subject.
- **Slow In & Slow Out (Easing)**: Never use linear keyframes for organic or UI motion (only for continuous conveyors/turntables).
- **Follow-Through & Overlapping Action**: Secondary parts (hair, cloth, ears, appendages, captions) settle 2–5 frames *after* the main body stops.
- **Exaggeration**: Push poses 15–25% beyond realism so they read clearly in small mobile viewports.

## 2. Aardman & Laika Tactile Stop-Motion System
For clay, paper, and handmade 3D:
- **Animate on Twos (12fps inside 24fps)** for character/prop motion to give authentic stop-motion weight; keep camera moves at 24fps only when smooth gliding is intentional.
- **Micro-Imperfections**: Perfect spheres look like CG. Add subtle clay displacement, fingerprint roughness maps, and slight asymmetric pose holds.
- **Physical Scale & Lighting**: Use realistic miniature camera focal lengths (50mm–85mm) and shallow depth of field (`f/2.8–f/4.0` equivalent) so objects feel palm-sized.

## 3. Swiss International Style & Bauhaus (Layout & Hierarchy)
For typography, title cards, and informational scenes:
- **Strict Grid Alignment**: Align text and graphic anchors to a 12-column or 8-point grid with generous outer safe margins (at least 8% on all sides, 12% for 9:16 Reels/Shorts).
- **Typographic Contrast**: Pair one heavy/expressive display weight with one clean, legible body weight. Never use more than 2 font families per project.
- **Color Discipline**: 60% dominant ground, 30% supporting surface/midtone, 10% high-contrast accent for the focal point.

## 4. Japanese *Ma* (間) & Sakuga Pacing
- **Intentional Stillness (*Ma*)**: Silence and stillness are part of the rhythm. Hold a key visual for 0.4s–0.8s after an energetic entrance so the viewer absorbs the message.
- **Tension & Release**: Alternate fast kinetic sequences (0.3s–0.5s beats) with calm wide/detail shots.
- **Silhouette Readability**: Every character/prop pose must be recognizable as a solid black silhouette.

## 5. Saul Bass Continuity ("One Camera" Anti-Slideshow Rule)
- **Never build a slideshow** of unrelated cards fading in and out.
- **Carry Motifs Across Cuts**: An object, color, camera direction, or geometric shape from the end of Shot A must physically transform into, reveal, or motivate Shot B (match cut, whip pan, scale-through, or morph).

## 6. Persian Visual & Typographic Harmony
- **RTL Reading Flow**: Camera entrances, text reveals, and visual progression in Persian-first videos should naturally respect right-to-left eye scan (or center-anchored symmetry).
- **Zero Broken Shaping**: Always shape Persian text via **HarfBuzz + FreeType** (never raw `PIL.ImageDraw.text` without `raqm`/HarfBuzz). Verify dots, *kashida*, and diacritics visually.
- **Font Pairing**:
  - *Playful / Clay / Tactile*: `Ario Dots 1`, `Arad`, `Peyda`
  - *Modern / Tech / Clean*: `Vazirmatn`, `IRANSansX`, `Estedad`
