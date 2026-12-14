---
name: blender-image-to-3d
description: Build clean, modular, game-ready 3D assets in headless Blender Python from multi-view turnaround concept art. Use when the user asks to turn a concept idea, prop, building, vehicle, or creature into a real piece-by-piece 3D model instead of a blobby AI mesh projection.
---
# Blender Image-to-3D

Create clean, properly proportioned 3D models by first generating multi-view turnaround concept art and then constructing real 3D sub-parts in headless Blender via Python scripts.

## When to Use

- Building original 3D props, buildings, stylized houses, furniture, vehicles, or creatures from scratch.
- Converting a 2D concept art description into a structured `.glb` asset with separate named parts and clean topology.
- Avoiding melted, high-poly blobby meshes caused by single-image 3D projections.

## Steps

1. **Generate Multi-View Turnaround Concept Art:**
   Generate a single turnaround sheet showing **front, side, back, and top** views at the same scale on a plain neutral background. Describe the visual style in plain descriptive words without naming copyrighted games or studios.

2. **Decompose Into Structural Parts:**
   Break the turnaround into concrete named components with real-world dimensions in meters (for example, for a house: `stone_base`, `main_walls`, `roof_beams`, `porch`, `chimney`, `door_frame`).

3. **Build Real 3D Parts in Blender Python:**
   Write a modular `bpy` / `bmesh` script that constructs each component cleanly with bevels, extrusions, inset windows/frames, and proper origin placement (bottom-center at `z = 0`, facing `+Y` or `+Z` per target engine). Do not project the 2D drawing onto a single sphere or cube.

4. **Assign Material Slots and Clean UVs:**
   Assign distinct material slots per surface type (stone, wood, metal, glass, painted trim) and run Smart UV Project or seam-based unwrapping onto a single square atlas ready for `uv-guided-pbr-texturing`.

5. **Inspect Multi-Angle Renders and Export GLB:**
   Render orthographic front, side, back, and 3/4 perspective check frames in headless Blender, verify proportions match the turnaround sheet, confirm zero inverted normals, and export compressed `.glb` (`export_apply=True`, `+Y` up for Three.js/glTF).

## Gotchas

- **Disagreeing Turnaround Views:** If the front and side views in the concept sheet contradict each other, regenerate the turnaround before modeling.
- **Floating Parts:** Overlap interlocking geometry by 1-2 cm so no light leaks appear between sub-meshes.
- **Unapplied Scale:** Always apply rotation and scale (`bpy.ops.object.transform_apply`) before UV unwrapping or GLB export.
