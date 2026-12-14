---
name: aaa-game-engine-stack
description: Architect AAA-grade 3D games by integrating proven open-source engine libraries instead of coding hard subsystems from scratch - covering Jolt Physics, Terrain3D, Effekseer VFX, Voxel Tools, and Recast Navigation across WebGL/Three.js, Godot 4, Unity, and Unreal.
---
# AAA Game Engine Stack

Plug battle-tested open-source AAA libraries into your 3D game architecture instead of writing fragile physics, terrain, particle, or pathfinding subsystems from scratch.

## Core Open-Source Pillars

1. **Physics & Vehicle Simulation — Jolt Physics:** `jolt-physics` (WASM) in Three.js/WebGL or `godot-jolt` in Godot 4 for rock-solid multi-body stability, raycast/wheeled vehicles, and deterministic collisions.
2. **Large-Scale Landscapes — Terrain3D:** GPU clipmap terrain sculpting, multi-texture splat painting, and foliage instancing (`Terrain3D` in Godot 4; chunked heightmaps + splatmap shaders + `InstancedMesh` in Three.js).
3. **Particle VFX — Effekseer:** Artist-grade explosions, fire, trails, sparks, and combat VFX (`EffekseerForWebGL` for Three.js, native runtimes for Godot/Unity/Unreal).
4. **Destructible Worlds — Voxel Tools:** Real-time diggable/destructible terrain (`godot_voxel`).
5. **AI Pathfinding & Crowd Avoidance — Recast Navigation:** `recast-navigation` (WASM) for navmesh generation, path queries, and local crowd avoidance.

## Integration Workflow & Gotchas

- Swap one bottleneck subsystem at a time behind a clean adapter (`PhysicsAdapter`, `NavAdapter`, `VfxPool`) and benchmark steady 60 FPS.
- Always `await` WASM initialization (`jolt-physics`, `recast-navigation`) before constructing the world.
- Verify `+Y` up coordinate system alignment when syncing physics/navmesh transforms to visual meshes.
