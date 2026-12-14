---
name: pro3d-game
description: Pure real-time 3D game development and interactive physics engine pipeline for Three.js r170+/WebGPU/TSL, Babylon.js, and PlayCanvas. Covers 60Hz interpolated rigid-body physics (cannon-es, JoltPhysics.js, Rapier WASM), three-mesh-bvh capsule character controllers, RaycastVehicle suspension, substepped XPBD cloth/ropes, gimbal-free procedural IK, GPGPU Boids/shallow-water, rigged GLB/VRM characters with hand sockets, radiometric lighting, and 60 FPS draw-call budgets.
---
# pro3d-game

Pure real-time 3D game development pipeline for browser-based 3D games, playable worlds, and interactive physics sandboxes at 60 FPS.

## Stage 0: Engine & Physics Stack

- **Primary 3D Engine:** Three.js `r170+` ES modules or `WebGPURenderer` + TSL.
- **Single-File HTML5 Physics (<200 bodies):** `cannon-es@0.20.0` (338 KB pure JS ESM).
- **Mesh-Exact Collision & Fast Raycasting:** `three-mesh-bvh@0.10.0`.
- **Heavy WASM Physics / Ragdolls / CCD (500+ bodies):** `jrouwe/JoltPhysics.js` or `@dimforge/rapier3d-compat`.
- **Cloth, Capes, Ropes:** Pure-JS substepped XPBD (`Float32Array`, 10-15 substeps).

## Stage 1: Real-Time Physics, Collision & Controllers

1. **Fixed 60Hz Timestep & Clamped Delta:** `const dt = Math.min(clock.getDelta(), 0.05)`.
2. **Zero-Jitter Render Interpolation:** Always copy `body.interpolatedPosition` and `body.interpolatedQuaternion` in `cannon-es` (or `lerp`/`slerp` by `alpha` in Rapier/Jolt).
3. **Colliders, Sleep & Contacts:** Rotate `CANNON.Heightfield` by `(-PI/2, 0, 0)`, enable `world.allowSleep = true` (false on active player/vehicle), set `collideConnected: false` on hinges, call `spring.applyForce()` in `postStep`, and read impact velocity on `collide` for velocity-scaled Tone.js SFX.
4. **Vehicle Tuning (`RaycastVehicle`):** `suspensionStiffness: 45-50`, `rollInfluence: 0.01`, `frictionSlip: 5-10`, `dampingRelaxation: 2.3`, `dampingCompression: 4.4`.
5. **Capsule Controllers (`three-mesh-bvh`):** Patch `computeBoundsTree` + `acceleratedRaycast`, `firstHitOnly = true`, ground-ray snap first, then 4-5 capsule `shapecast` substeps with pre-allocated scratch vectors.

## Stage 2: Characters, Procedural IK & Organic Worlds

- Load real `.glb`/`.vrm` characters (`SkeletonUtils.clone()`, `frustumCulled = false`), sync handheld props in world space after `mixer.update(dt)` + `handBone.updateWorldMatrix(true, false)`.
- Enforce asymmetric 4-phase heavy-weight gait curves, gimbal-free `Matrix4.makeBasis(X, Y, Z)`, and `HalfFloatType` fallback on `GPUComputationRenderer`.

## Stage 3: Radiometric Lookdev & 60 FPS Budgets

- `ColorManagement.enabled = true`, `SRGBColorSpace` on albedo, `NoColorSpace` on data maps, `AgXToneMapping`/`NeutralToneMapping`, `HalfFloatType` + selective Bloom (`threshold >= 1.05`) + `OutputPass()`.
- Assign `PMREMGenerator` output only to `scene.environment` (never `scene.background`).
- Keep draw calls `<100` desktop (`<50` mobile) via `InstancedMesh`/`BatchedMesh`, `dpr <= 2`, and explicit `.dispose()` / WASM `.destroy()` / `.free()`.
