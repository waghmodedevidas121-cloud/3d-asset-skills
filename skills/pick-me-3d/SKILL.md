---
name: pick-me-3d
description: True 3D Stylized Modular Animation Studio Engine (v4.3) for Pick Me 3D 16:9 widescreen YouTube long-form stories, explainers, and interactive Three.js studios. Hybrid Blender-Sculpted 3D Heads + Dynamic 2D UV CanvasTexture Faces, 6-Rule Studio Character Coloring & 2-band hue-shifted cel shading, conformal 3D clothing and seamless curved-tube limbs, Porcelain + FG-MG-BG depth-traced lighting, 0.000m Socket IK props, chunk-by-chunk zero-sin() organic acting, and Miko-inspired hybrid continuous/5-cut 16:9 cinematography.
---
# Pick Me 3D (v4.3 — Hybrid 3D Head + UV Canvas Face & Master Studio Engine)

Code-gated 16:9 widescreen (`24fps` / `60fps` interactive) True 3D Stylized Animation Engine. Always understand and visualize each character's age, anatomy, silhouette, and expression first; build modular 3D characters with Hybrid Blender-Sculpted 3D Heads + Dynamic 2D UV CanvasTexture Faces; color with the 6-Rule Studio Character Coloring Lock; light with Porcelain + FG->MG->BG Depth-Traced Shading; direct with the Hybrid Continuous / 5-Cut Camera System; and visually inspect every QA contact sheet before shipping.

## Modular Multi-Folder Studio Architecture

Organize scenes into ES modules (`index.html`, `css/styles.css`, `js/engine/`, `js/character/`, `js/objects/`, `js/environment/`, `js/chunks/`, `js/camera/`, `js/main.js`) using `https://cdn.jsdelivr.net/npm/three@0.170.0/` in `importmap`.

## Unskippable 5-Step Production & QA Pipeline

1. **Step 0 — Understand & Visualize First -> Hybrid 3D Head + UV Canvas Face & 6-Rule Coloring Lock:**
   - **Age-True Anatomy:** Children have short tucked necks (`head_z = z_shld + 0.150-0.160 * head_s`, ~4.0-4.8 heads tall). Adults use `head_z = z_shld + 0.215-0.220 * head_s` (~5.5-6.5 heads tall).
   - **Hybrid Face Standard:** Front-only planar UV on sculpted 3D Head + `512x512` transparent RGBA `CanvasTexture` for 100% flush eyes, blinks, brows, blush, tears, and lip-sync mouths.
   - **6-Rule Studio Coloring Lock:** (1) Zero `#000000` (use `#1F1A2E` Dark Plum-Indigo), (2) 2-band hue-shifted cel shading, (3) Character-only outlines (zero-outline backgrounds), (4) Colored inner garment lines, (5) Value & complementary contrast, (6) Soft cool-blue radial contact shadows.
   - **5-Gate Visual Anatomy Audit:** Multi-angle turnaround (`0°/45°/180°` + Face Close-Up) checking neck/posture, age-true proportions, flush UV face, zero clipping, and silhouette/color separation.
2. **Step 1 — FG->MG->BG Depth-Traced Lighting, `0.000m` Socket IK & Hybrid Camera:**
   - Matte skin (`roughness >= 0.72`), metallic props (`roughness: 0.29, metalness: 0.84`), selective bloom (`threshold: 1.85`), exponential BG depth fog (`fogNear: 7`, `fogFar: 30-36`).
   - Zero-`sin()` chunk-by-chunk acting (2.5-3.8s beats, Eye-First lead, Listener Reaction Lag `+0.16s-0.24s`, 24fps RMS audio-lead lip-sync).
   - Hybrid Camera: continuous motivated drift (`1-3%`) + 4 Continuous Moves (Rack-Focus Push-In, Crash Zoom-Out, Object Track, Whip Pan) + 5 Authorized Cuts (Action Match, 180° OTS Reverse, World/Palette Flip, Same-Frame Time-Jump, Motion-Carry Handoff).
3. **Step 2 — 2x Hand/Prop Grip & Gaze QA:** Verify `0.000m` socket locks.
4. **Step 3 — Multi-Panel Visual QA Contact Sheet:** 6-to-16-panel QA sheet verifying 0 JS errors, headroom, lighting, expressions, and zero clipping.
5. **Step 4 — Interactive ZIP (R&D Default) vs. Code-Gated 16:9 24fps MP4:** Deliver modular HTML5 studio `.zip` + QA sheet, or render 24fps MP4 with `Freezedetect = 0` and mux studio audio.
