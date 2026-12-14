---
name: stylized-3d-cast-and-sets
description: Build original, age-true stylized 3D characters and zero-outline 3D environments completely from scratch in headless Blender (BMesh + GLB) and Three.js using the Hybrid 3D Sculpted Head + 2D UV Canvas Face system and 6-Rule 2-Band Hue-Shifted Cel Shading. Use whenever the user asks to design, sculpt, model, or QA-check new 3D story characters, cast turnarounds, prison/room/exterior 3D sets, or stylized cel-shaded worlds without reusing old chibi presets or copying example GLBs.
---
# Stylized 3D Cast and Sets

Build every 3D story character and 3D environment from scratch in headless Blender and render them cleanly in Three.js with 2-band hue-shifted cel shading, flush Hybrid 2D UV Canvas faces, and mandatory visual turnaround QA.

## Core Philosophy (Zero Copy, Zero Presets)

Never copy-paste an example `.glb` mesh and merely recolor it into a new character, and never fall back to stubby Nendoroid/chibi presets or primitive sphere heads. Build every cast member and every set from scratch so each character owns a distinct height, silhouette, posture, jaw/cheek sculpt, hairline, and garment cut.

## Part 1: From-Scratch 3D Character Pipeline

1. **Lock the Character Visualization Spec First (Step 0A):** Define age bracket, target height (`1.15m` child to `1.77m+` adult), build width, posture lean, head-to-body ratio, age-true neck factor, jawline shape, hairstyle, and signature outfit.
2. **Sculpt an Independent Organic 3D Head via BMesh (Step 0B):** Start from a `56x36` UV sphere (`-Y` front, `+Z` up) and apply anatomical BMesh deformations (temple/forehead trim, jawline taper, gonial angle, submental underside cut, balanced chin drop `0.014-0.018`, cheekbone hollow, orbital sockets, brow ridge, 3D nose) + `SUBSURF (1)`. Keep `head_h` near `1.04-1.08`.
3. **Build a 360-Degree Welded Hair Dome:** Carve an open face window above brows, smooth boundary vertices with `bmesh.ops.smooth_vert`, apply `SOLIDIFY (0.012-0.016)` + `SUBSURF (1)`.
4. **Project Front-Only Planar UVs for the Hybrid 2D UV Canvas Face (Step 0C):** Project planar UVs strictly onto front-facing polygons (`poly.normal.y < -0.15`) and park back-of-head UVs at `(0.01, 0.01)`. Alpha-composite a `512x512` transparent RGBA `CanvasTexture` over the 2-band cel skin shader for eyes, smooth curved blinks, gaze darts, brows, blush, tears, and lip-sync mouths.
5. **Build Age-True Body and Thick Double-Walled Garments (Step 0D):** Smooth shoulder slopes (`z_shld - 0.040`), conformal belts `+14mm` inside open jackets, hair clearing ears/glasses by `+24-26mm`, shoe soles grounded at `Z = 0.0`.
6. **Run the 6-Panel 5-Gate Visual Turnaround Audit (Step 0E):** Render `0° Front`, `45° 3/4`, `180° Back`, `90° Side`, and `Face Close-Ups` in Blender Cycles (`use_denoising = False`, `view_transform = "Standard"`).

## Part 2: From-Scratch 3D Environment and Set Pipeline

1. **Block at Real Human Scale with Camera Clearance:** Doors `2.05-2.20m`, ceilings `3.2-3.8m`, beds `0.48m`, tables `0.75m`, chairs `0.45m`.
2. **6-Rule 2-Band Cel Materials with Zero Outlines on Sets:** Reserve `#1F1A2E` silhouette outlines strictly for characters so they pop against any room or exterior.
3. **Layer FG, MG, and BG Depth:** Darker FG framing silhouettes, muted low-contrast MG walls/furniture, subtle emissive BG accents.
4. **Bevel Hard Edges and Ground Every Prop:** `0.002-0.012m` bevels and soft cool-blue radial contact shadow discs.
5. **Run a 4-Panel Set Visual QA Sheet:** Wide Front, 3/4 Establishing, Isometric, and Character Scale Check.

## Three.js Gotchas

- Never call `mesh.add(outline)` inside `root.traverse()` (collect meshes into an array first).
- Use `0.0038-0.0042m` outline on body/head, `0.0020m` on badges/mustaches, zero outline on thin wire glasses.
- Always set `scene.cycles.use_denoising = False` in headless Linux Blender.
