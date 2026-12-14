---
name: low-poly-tree-generation
description: Generate game-ready low-poly 3D trees, bushes, and foliage in headless Blender Python using real 3D branching trunks, repeating bark textures, and transparent alpha-cutout leaf cards. Use when populating 3D worlds, cities, islands, or games with lightweight, stylized, or realistic vegetation.
---
# Low-Poly Tree Generation

Build performant, attractive 3D trees and foliage for real-time games by combining real 3D trunks and branches with alpha-cutout leaf cards mapped to a transparent foliage atlas.

## When to Use

- Adding trees, hedges, street planters, flowers, or island vegetation to Three.js, Godot, Roblox, or Unity scenes.
- Replacing ugly primitive sphere/cone placeholder trees with crisp game-ready foliage.
- Keeping triangle counts and draw calls low while achieving lush silhouettes.

## Steps

1. **Generate Foliage Assets (2 Textures Only):**
   - **Tileable Bark Texture:** Seamless vertical bark albedo (and optional normal/roughness) matching the scene's art style.
   - **Transparent Leaf & Plant Sheet:** Single square PNG on a true transparent background containing 4-6 clustered leaf/twig silhouettes.

2. **Build 3D Trunk and Branches in Blender Python:**
   Generate tapered multi-segment trunks with organic slight bend and 3-5 primary/secondary branches using `bmesh` cylinders or skin/curve meshes (6-8 sides for trunks, 5-6 sides for branches, smooth shaded).

3. **Place Oriented Leaf Cards:**
   Cluster slightly curved or crossed low-poly quad cards around branch tips, randomized in scale, tilt, and rotation. Transfer radial outward vertex normals from the canopy center onto leaf cards so lighting wraps softly like a volume.

4. **Configure Alpha-Cutout Materials and Export:**
   Set leaf card materials to **Alpha Clip / Alpha Test (`alphaTest: 0.45` in Three.js, `doubleSide: true`)** rather than alpha blending to prevent depth-sorting artifacts and keep shadow casting clean. Export as `.glb` ready for `InstancedMesh` scattering.

5. **Verify Silhouette and Triangle Budget:**
   Render a 360-degree check (front, side, top-down) and verify triangle count (target 300-1,500 tris per hero tree) and zero opaque white halos around leaf cutouts.

## Gotchas

- **White Fringe Halos:** Dilate leaf RGB colors outward into transparent pixels (alpha bleeding cleanup) in Python before packing.
- **Alpha-Blend Sorting Bugs:** Never use `transparent: true` without `alphaTest` on dense overlapping foliage cards.
- **Flat Card Lighting:** Blend vertex normals outward from each foliage cluster center so back-facing cards never turn pitch black.
