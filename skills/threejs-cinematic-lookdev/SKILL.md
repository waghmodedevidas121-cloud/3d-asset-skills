---
name: threejs-cinematic-lookdev
description: Production Three.js lookdev, radiometric lighting physics (r155-r187+), PBR albedo calibration, cinematography contrast ratios, Kelvin separation, shadow engineering (PCF/PCSS/ContactShadows/CSM/texel-snapping), Cycles UV1 GI baking, volumetric atmosphere, RectAreaLight LTC softboxes, organic environment shaders, post-processing, camera optics, responsive 16:9/9:16 framing, and scroll/spline cinematography.
---
# threejs-cinematic-lookdev

Master engineering playbook for physically calibrated lighting, shadow stabilization, GI baking, volumetrics, organic environment shaders, post-processing, PBR materials, and optical camera direction in Three.js (r155-r187+).

## 1. Radiometric Light Units & Tone Mapping

- Modern Three.js r170+ ES modules only; candela units (`decay = 2`) at 1 unit = 1 meter.
- `ColorManagement.enabled = true`, `SRGBColorSpace` on color maps, `NoColorSpace` on data maps.
- Tone mapping: `NeutralToneMapping` (product accuracy), `AgXToneMapping` (cinematic HDR & Blender 4.0+ parity), `ACESFilmicToneMapping` (punchy contrast). Never leave `NoToneMapping` on PBR scenes.
- Keep dielectric albedos within sRGB `50-240`; metals need sRGB `180-255` reflectance + 32-bit `.hdr`/`.exr` IBL.

## 2. Cinematography Ratios, HDRI IBL & Negative Fill

- ASC additive contrast ratio `(Key + Fill) : Fill`: Commercial `2:1`, Dramatic `4:1`, Chiaroscuro `8:1` (`environmentIntensity: 0.2-0.4`).
- Warm `3200K-4200K` key/practicals vs cool `6500K-9000K` sky fill.
- Control global IBL via `scene.environmentIntensity` / `scene.environmentRotation`; align shadow-casting key light to brightest HDRI texel.
- `RectAreaLight` requires `RectAreaLightUniformsLib.init()` (WebGL) or `RectAreaLightNode.setLTC(...)` (WebGPU).

## 3. Shadow Engineering & GI Baking

- `THREE.PCFShadowMap` (`PCFSoftShadowMap` removed in r186), tight shadow frustum, `1024-2048` mapSize, `normalBias: 0.02-0.08`, `bias: -0.0005..-0.0001`.
- Use PCSS, `ContactShadows`, texel-snapped frustums, CSM (`lambda = 0.5`), or Blender Cycles UV1 `.hdr`/`.exr` lightmaps (`texture.channel = 1`, `flipY = false`).

## 4. Volumetrics, PBR Gotchas & Post-Processing

- Low `FogExp2` (`~0.02`), ORM maps (`metalness: 1, roughness: 1`), `HalfFloatType` render targets, selective bloom (`threshold >= 1.0`), `OutputPass()` last (or `ToneMappingEffect` last in `pmndrs/postprocessing` with `renderer.toneMapping = NoToneMapping`).

## 5. Organic Environment Shaders & 3-Plane Depth

- World-normal slope moss blending (`smoothstep(0.55, 0.85, worldNormal.y + fbm * 0.25)`), waterline wetness (`0-0.20m` above `waterY`, roughness `0.10-0.18`), clear water (Beer-Lambert depth + Voronoi caustics + Schlick Fresnel + `uRipples[8]`), and 3-plane architectural framing.

## 6. Camera Optics & Responsive Framing

- `camera.filmGauge = 36` (`24mm` establishing, `35mm` story, `50mm` natural, `85mm` portrait); push `camera.near` (`0.25-1.0`) to prevent z-fighting.
- Preserve horizontal FOV on narrow 9:16 viewports; sync `Lenis({ autoRaf: false })` inside `gsap.ticker` with `lagSmoothing(0)`.
