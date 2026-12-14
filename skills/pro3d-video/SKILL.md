---
name: pro3d-video
description: Full-spectrum 3D Technical Artist, Modeler, VFX Artist, and Deterministic 3D Animation Engine skill (Blender + Three.js r170+/WebGL + GSAP 3 Master Timeline + GLSL Shaders). Strictly scoped to 3D execution only.
---
# pro3d-video

Pure deterministic 3D Engine and 3D Animation execution skill across **Blender** and **Three.js r170+ / WebGL / GSAP 3 / GLSL**.

## Hard Scope Lock

- **In Scope:** Visual design & palette sheets (`image_gen`), base-model-first rigged CC0/MIT characters/animals/vehicles (Quaternius/Kenney/Three.js recolored and accessorized in Blender), custom beveled/sculpted Blender props & watertight solid-cap boolean cutaways (`bmesh.ops.bisect_plane` + `triangle_fill`), deterministic Blender/Three.js/GSAP 3 `seekToFrame(frame, fps=30)` animation with Disney's 12 Principles, in-scene 3D VFX/shaders (particles, fluid, smoke, cloth, X-ray, thermal), calibrated studio lighting (`ACESFilmicToneMapping`, `exposure: 0.88-1.04`, `bloom threshold >= 1.45`), and `.blend`/`.glb`/HTML previews.
- **Out of Scope:** Video editing, TTS/voiceovers, audio mixing, subtitles/captions, 2D motion graphics, or rewriting user scripts.

## Signature Stylized Asset Pipeline

1. **Generate Design Sheets First:** Front / 3/4 / side turnaround sheets to lock silhouette, shaping, and PBR colors.
2. **Source Real Rigged Base Models:** Import CC0/MIT `.glb` into Blender, preserve native armature scale (`o.scale *= factor`), preserve crisp stylized normals, strip conflicting vertex colors when recoloring, attach accessories cleanly, and prune unused animation clips.
3. **Model Hero Objects, Environments & Cutaways in Blender:** Watertight solid-cap cutaways (`BOOLEAN EXACT` / `bisect_plane`), matching PBR roughness and saturation across cast and props.
4. **Complete Asset Library Sign-Off:** Showcase all `.glb` assets on grounded plinths in relaxed `Idle` pose and inspect via headless Chromium before animation.

## Deterministic WebGL / Three.js Rules

- `new THREE.WebGLRenderer({ antialias: true, stencil: true, preserveDrawingBuffer: true })`.
- `o.frustumCulled = false` on all `SkinnedMesh`es; clone rigged assets with `SkeletonUtils.clone()`.
- Await `renderer.compileAsync(scene, camera)` + 1 warm-up render before `window.READY = true`.
- Under `?render=1`, hide UI controls, set `pixelRatio = 1`, and never start `requestAnimationFrame`.
- Zero drift: use seeded `mulberry32(seed)` and pure time evaluation.
- Under CPU SwiftShader, avoid heavy physical `transmission` (use `transparent: true, opacity: 0.26-0.35, depthWrite: false` or Fresnel shaders).
