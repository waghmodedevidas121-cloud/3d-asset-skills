---
name: zack-cinematic-3d-engine
description: Advanced Zack D. Films-grade 3D explainer cinematography, rendering, and deterministic animation engine for 9:16 Shorts, Reels, and 16:9 explainers. Combines a subject-relative (az, el, fill) PCHIP monotone-cubic continuous camera solver, Halton sub-frame accumulation (motion blur, physical DOF, soft shadows, NaN-safe bloom, filmic grade), pure-function word-synced animation (film.act(t)), Blender .glb custom characters and solid-cap boolean cutaways, SDF hand/prop contact verification, and automated 10-gate visual QA.
---
# zack-cinematic-3d-engine

Studio-grade 3D explainer cinematography and rendering system modeled on viral 3D Shorts (Zack D. Films level), supporting custom Blender `.glb` characters, real boolean cutaways, and multi-language VO.

## 5-Stage Pipeline

1. **Stage 0 — Audio-First Timeline:** Lock VO first, measure exact line & word timestamps, mix to `-14 LUFS` (`<-1.5 dBFS` peak), place SFX strictly on visible events, chunk captions <=3 words at `78%` frame height.
2. **Stage 1 — Blender `.glb` Models, Solid Cutaways & Isolated Stations:** Watertight `bmesh.ops.bisect_plane` + `triangle_fill` cutaways, named hand prop sockets, and isolated cutaway stations at `station(i) = [40*(i+1), 30, 0]` reached via 3D card-flip transitions.
3. **Stage 2 — Subject-Relative PCHIP Continuous Camera (`az, el, fill`):**
   - Vertical FOV locked at `42°`; caption-safe vertical framing (`subjectY = 0.44`).
   - C1-smooth monotone-cubic `pchip` curve (`0.6*smoothstep + 0.4*linear`) with 11 shot moves (`macroPush`, `pullBack`, `pushIn`, `slowPush`, `orbit`, `whip`, `flip`, `reveal`, `follow`, `topDown`, `lowAngle`).
4. **Stage 3 — Pure-Function Word-Synced Animation (`film.act(t)`):** Zero accumulated state, zero `Math.random()`, Disney's 12 Principles, zero dead shots.
5. **Stage 4 — Halton Sub-Frame Optical Rendering (`n=4` preview / `n=16` final):** 180° motion blur (clamped inside active `flip` track), distance-adaptive Halton-disk physical DOF, jittered soft shadows, set-aware `CubeCamera` -> `PMREMGenerator`, NaN-clamped bloom (`strength: 0.10, threshold: 0.92`), filmic shoulder (`0.72`), grain (`0.012`), GPU 3D card-flip shader.
6. **Stage 5 — 10-Gate Visual & SDF Contact QA:** Inspect headless Chromium contact sheets (`?render=1`), verify SDF hand/prop contact (`>= -1.0mm` penetration, `<= 4.0mm` gap), 30 fps, `-14 LUFS`, zero flash frames.

## Gotchas

- Never combine `samples: 4` MSAA + `stencilBuffer: true` + `HalfFloatType` on the same `WebGLRenderTarget`.
- Clamp accumulated RGB (`clamp(c, 0.0, 32.0)`) and strip `NaN` before bloom.
- Set `frustumCulled = false` on all rigged `SkinnedMesh`es and disable `requestAnimationFrame` under `?render=1`.
