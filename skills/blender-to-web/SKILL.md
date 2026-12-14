---
name: blender-to-web
description: Take a Blender model to a live web page - the export-to-Three.js handoff, cutting a heavy procedural model down without losing its look (measure by section, cut only what cannot be seen, bake the real materials, per-part colour, named section nodes, meshopt), the page patterns that make it land (film hero, a still that dissolves into live 3D, view modes, teardown), fallbacks and proof. Use for a Blender-backed 3D hero or product page, a model that must come apart or be recoloured in the browser, or "put this Blender model on a website". Not for building the model itself (that is blender-by-parts or general Blender work).
---
# Blender to Web

Turn a Blender model into a working browser experience.

## Routes

- **Light, purpose-built asset:** Model for the browser from the start and follow the contract + verification checklist.
- **Heavy, detailed procedural model:** Measure by section, cut only what cannot be seen, bake procedural materials to unique-UV texture sets, bake AO into vertex colors, store per-part color attributes (`_PARTCOLOR`), export named section nodes, compress with meshopt + WebP, and verify with side-by-side renders.

## Write the Contract First (`web.json`)

- **Model:** root node name, one named node per section in page order, triangle budgets, emissive list, excluded collections.
- **Page:** sections, colors, hero camera (`camera_at_frame.py`), file mapping, and generated `manifest.json` (`scripts/finish.py`) as the single source of truth for counts and positions.

## Heavy-Model Pipeline

1. Measure by section (`measure_sections.py`).
2. Set budgets by where each file is seen (heavy for solo hero, light for multi-instance).
3. Cut unseen interior faces, loose pieces <1.5 mm, and flat over-segmentation; decimate last and lightly.
4. Bake Principled base color, roughness, and metallic per joined bake group.
5. Bake ambient occlusion into vertex colors + `_PARTCOLOR` attribute.
6. Export one named node per section with meshopt compression and WebP textures.
7. Verify fresh import counts and side-by-side comparison renders (`compare_*.jpg`).

## Browser Finish & Verification

- Separate hover, drag, and click pointer intent; bound motion; pause when offscreen or hidden; serve film/stills fallback on mobile, coarse pointers, reduced motion, or data saver.
- Page patterns: film hero, still-to-live-3D dissolve from the same camera, precompiled view modes (metal/section/blueprint/part), axial teardown, and dark-stage product lighting.
- Inspect the live browser render visually across all states (idle, hover, drag, view modes, teardown, fallback, no WebGL) and measure draw calls, triangles, payload, and frame time.
