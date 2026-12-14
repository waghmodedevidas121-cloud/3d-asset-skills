---
name: a3cae-threejs-engine
description: Advanced 3D Creation and Animation Engine (A3CAE) for Three.js enforcing a research-first, zero-scratch production pipeline: rigged glTF/GLB and VRM SkinnedMesh characters, decoupled hand bone sockets, shared-skeleton modular outfits, AnimationMixer crossfade/additive blending, single-HTML procedural PBR/PMREM/organic ecosystem architecture, spine-wave wildlife steering, WebGPU and TSL node shaders, gltf-transform Draco/Meshopt/KTX2 optimization, and InstancedMesh/BatchedMesh draw-call budgets.
---
# a3cae-threejs-engine

Production Three.js studio workflow distilled from official Three.js docs (through r187) and studio creator breakdowns.

## Core Production Rules

1. **Research and Integrate First:** Use proven libraries and rigged `.glb`/`.vrm` assets for humanoids/animals instead of hand-coding primitive spheres/cylinders.
2. **Single-HTML High-Fidelity Architecture (Zero External Assets):**
   - Procedural 256/512 Canvas PBR maps (`SRGBColorSpace` albedo + roughness/bump).
   - Noise-displaced organic geometry (`IcosahedronGeometry` + 3D FBM + `computeVertexNormals()`) and tapered `TubeGeometry` along `CatmullRomCurve3`.
   - Offline `PMREMGenerator.fromScene(envScene, 0.04)` baked into `scene.environment`.
   - World-normal slope moss/snow blending + waterline wetness (`0-0.20m` above `waterY`, roughness `0.10-0.18`).
   - Clear water with submerged `InstancedMesh` pebbles, animated Voronoi caustics, Beer-Lambert depth, Schlick Fresnel, and interactive `uRipples[]`.
   - Dense `InstancedMesh` micro-detail (`<30` draw calls) and vertex-shader spine-wave wildlife steering.
   - `AgXToneMapping`/`NeutralToneMapping`, tight shadow frustums, restrained bloom, minimal diegetic HUD.
3. **Character Rigging, Bone Sockets & Modular Outfits:**
   - Clone with `SkeletonUtils.clone()`; set `frustumCulled = false` on every `SkinnedMesh`.
   - Decoupled world-space hand socket sync after `mixer.update(delta)` + `updateWorldMatrix(true, false)`.
   - Shared-skeleton modular outfits: remap garment `skeleton.bones` by bone name while preserving `skinIndex` and `boneInverses`, then call `skeleton.update()`.
4. **Animation Systems & Blending:** `crossFadeTo` with `warp`, `AnimationUtils.makeClipAdditive`, In-Place Mixamo clips with velocity-matched `timeScale`, `vrm.update(delta)` for spring bones.
5. **WebGPU, TSL & Asset Optimization:** `WebGPURenderer` + `three/tsl` (`await renderer.init()`), `instancedArray` compute shaders, `gltf-transform` (Draco for static, Meshopt for skinned/morphs, KTX2/BasisU), `<100` desktop / `<50` mobile draw calls, `dpr <= 2`, `compileAsync`, and explicit `.dispose()`.
