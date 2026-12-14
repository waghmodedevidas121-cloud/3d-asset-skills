---
name: mod3d
description: Complete modular 3D and creative HTML5 production system covering every visual style (photorealistic, stylized/Ghibli, architectural, modular characters, interactive 2.5D/editorial, fluid shaders, procedural IK/heavy-weight animation, and GPGPU worlds). Unites Three.js r170+/WebGPU/TSL, Babylon.js, PlayCanvas, OGL, PixiJS v8, simplex-noise, d3-delaunay Voronoi, three-bvh-csg, manifold-3d, bitECS/Miniplex, Tone.js, GSAP/Lenis, CSS/SVG atmospheric grain, GDC trim-sheet architecture kits, modular character skeletons/sockets/atlas merging, 3D Wave Function Collapse, gimbal-free analytical IK with asymmetric heavy-weight gait timing and mechanical actuators, and automated pre-ship QA.
---
# mod3d

Production-grade modular 3D and creative HTML5 architecture skill distilled from studio open-source codebases, GDC modular level design, trim-sheet standards, and AAA procedural IK craft.

## Master Decision Matrix

1. **HTML5 Visual Engines:** Three.js `r170+` / WebGPU + TSL (custom 3D/PBR), Babylon.js (Havok + Inspector), PlayCanvas (WebGPU + Gaussian Splatting), OGL (~29 KB fluid/shader), PixiJS v8 (2D/2.5D editorial).
2. **Companion Libraries:** `simplex-noise`, `d3-delaunay`, `three-bvh-csg`, `manifold-3d`, GSAP 3 + Lenis, Tone.js, CSS/SVG `<feTurbulence>` grain.
3. **Non-Negotiable Production Rules:**
   - **Grid & Pivot Discipline:** Power-of-two metric modules (`4m -> 2m -> 1m -> 0.5m`); never mirror via negative scale (`scale.x = -1`).
   - **Anti-CAD & Organic Naturality:** Beveled `ExtrudeGeometry`, `LatheGeometry`, CSG, `simplex-noise` breakup, sphere-projected foliage normals, `customDepthMaterial` shadows.
   - **Radiometric Color & Crisp Sky:** `ColorManagement.enabled = true`, `SRGBColorSpace` on color maps, `NoColorSpace` on data maps, `AgXToneMapping`/`NeutralToneMapping`, `HalfFloatType` + `OutputPass`, never PMREM on `scene.background`.
   - **Character Rig & Socket Safety:** `SkeletonUtils.clone()`, `frustumCulled = false`, decoupled world-space hand sockets, bone-name `skinIndex` remapping.
   - **Zero-Leak Memory:** Ref-counted `AssetRegistry`, close `ImageBitmap` sources before `texture.dispose()`, `renderer.renderLists.dispose()`.
   - **Procedural IK & Heavy-Weight Timing:** Asymmetric 4-phase gait curves, staggered tripod triggers (`0ms/45ms/90ms`), gimbal-free `Matrix4.makeBasis()`, hydraulic pistons, ground-normal ankles, 3D torque recoil, non-mirrored GPGPU water UVs.
   - **Real Physics & Collision:** `cannon-es@0.20.0`, `three-mesh-bvh@0.10.0`, `JoltPhysics.js`/`rapier3d-compat`, substepped XPBD; clamped `dt` and `body.interpolatedPosition`/`interpolatedQuaternion`.

## Pre-Ship Automated Audit Gate

Run `python3 scripts/audit_mod3d.py path/to/scene.html` and fix every `FAIL` until `MOD3D AUDIT PASSED (0 FAILS)`.
