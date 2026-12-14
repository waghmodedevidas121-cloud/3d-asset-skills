---
name: pro3js
description: Master 6-stage decision-gated pure 3D & creative HTML5 production pipeline uniting Three.js r170+/WebGPU/TSL, Babylon.js, OGL, PixiJS v8, Blender, simplex-noise, d3-delaunay Voronoi, three-bvh-csg/manifold-3d, cannon-es/JoltPhysics/Rapier/three-mesh-bvh real physics & collision, Tone.js, GSAP/Lenis, CSS/SVG atmospheric grain, organic botanical/Ghibli shaders, radiometric lighting, camera optics, rigging, procedural IK/heavy-weight animation timing, asset-optimization, and mandatory automated pre-ship code/visual QA gates.
---
# pro3js

Unified 6-stage decision-gated pure 3D and creative HTML5 production pipeline.

## Stage 0: Runtime, Multi-Engine & Companion Library Gate

- **Three.js r170+ ES Modules / WebGPU + TSL** for custom 3D worlds; **Babylon.js** for batteries-included Havok/Water/Inspector; **OGL** (~29 KB) for lightweight fluid/shader canvases; **PixiJS v8** for 2D/2.5D parallax.
- **Physics & Collision:** `cannon-es@0.20.0`, `three-mesh-bvh@0.10.0`, `JoltPhysics.js`, `@dimforge/rapier3d-compat`, substepped XPBD.
- **Procedural & Polish:** `simplex-noise`, `d3-delaunay`, `three-bvh-csg` / `manifold-3d`, GSAP 3 + Lenis (`autoRaf: false`), Tone.js, CSS/SVG `<feTurbulence>` film grain.

## Stage 1: Lookdev & Aesthetic Direction Gate

Lock target style (Photoreal Dark-Studio, Natural Daylight/Twilight, or Painterly/Ghibli), contrast ratio (`4:1-6:1`), palette, and hero silhouette before modeling.

## Stage 2: Sculpted Modeling, Real Assets, Physics & Heavy-Weight IK Gate

- **Anti-CAD & Zero-Scratch Characters:** Real rigged `.glb`/`.vrm` assets; carved `three-bvh-csg`/`manifold-3d`, beveled `ExtrudeGeometry`, `LatheGeometry`, Voronoi paving, and veined leaf-card botanicals with outward dome normals.
- **Real Physics & Rigging:** Clamped `dt`, `body.interpolatedPosition`/`interpolatedQuaternion`, `SkeletonUtils.clone()`, `frustumCulled = false`, world-space hand sockets, asymmetric 4-phase heavy gait, and gimbal-free `Matrix4.makeBasis()`.

## Stage 3: Radiometric Lighting & Atmosphere Gate

- `ColorManagement.enabled = true`, `AgXToneMapping`/`NeutralToneMapping`, `HalfFloatType` `EffectComposer` -> selective Bloom (`threshold >= 1.2` for metals) -> `OutputPass()`.
- Dark-studio strip-softbox IBL (`environmentIntensity: 0.35-0.48`, `exposure: 0.85-0.95`) for machined metals; never assign `PMREMGenerator` output to `scene.background`.

## Stage 4: Camera Optics & Framing Gate

- `camera.filmGauge = 36` (`24mm` establishing, `35mm` story, `50mm` hero, `85mm` macro); preserve horizontal FOV on mobile.

## Stage 5: Asset Compression & 60 FPS Performance Gate

- `gltf-transform` (Draco/Meshopt/KTX2), `<100` draw calls desktop (`<50` mobile), `dpr <= 2`, explicit `.dispose()`.

## Stage 6: Mandatory Automated Pre-Ship Pass/Fail QA Gate

Verify 0 FAIL items: modern r170+ ESM, `HalfFloatType` + `OutputPass`, `#include <tonemapping_fragment>` + `#include <colorspace_fragment>` on surface shaders, no PMREM on `scene.background`, no raw BoxGeometry hero architecture or solid sphere trees, `frustumCulled = false` + `SkeletonUtils.clone`, active tone mapping, gimbal-free IK, and interpolated physics.
