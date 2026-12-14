---
name: uv-guided-pbr-texturing
description: Paint 2K UV-guided PBR textures (Color, Normal, Roughness, Height), animated flipbook glow skins, and face-blinking sheets for 3D models using Blender UV unwrapping, Target + Edge Guide maps, and AI image generation. Use whenever upgrading low-poly or flat-shaded 3D meshes, buildings, props, weapons, or vehicles to AAA-grade PBR materials without manual hand-painting.
---
# UV-Guided PBR Texturing

Turn flat or low-poly 3D meshes into crisp 2K PBR-textured game assets by exporting UV Target and Edge Guide maps from Blender, painting the full UV sheet in one pass with image generation, and deriving matched Normal, Roughness, and Height maps.

## Steps

1. **Pack a Single Square UV Atlas in Blender:**
   Unwrap the target mesh cleanly onto one square UV space (0.0 to 1.0) with consistent texel density and 4-8px island padding.

2. **Export Two Helper Guide Maps (1024x1024 or 2048x2048):**
   - **Target Map:** Each UV island filled with its distinct flat base color on a neutral dark background.
   - **Edge Guide:** Matching white-on-black UV wireframe / cavity / sharp-edge line map.

3. **Paint the Color Sheet in One Shot:**
   Send the **Target Map**, **Edge Guide**, and **Concept/Style Reference** (in that order) to the image generator. Paint every UV island strictly within colored regions and edge lines with zero layout shift.

4. **Generate Relief and Derive Full PBR Maps:**
   - Generate a grayscale **Relief / Height Map** from the painted 2K Color sheet.
   - Compute tangent-space **Normal Map** (Sobel gradients, OpenGL +Y convention for Three.js/glTF) and calibrated **Roughness Map** in Python (NumPy + Pillow / OpenCV).
   - Verify identical dimensions and UV alignment before packing into `.glb` via `Principled BSDF`.

5. **Optional Animated Skins and Face Flipbooks:**
   - **Animated Skin:** Black-and-white **Glow Mask** + **4x4 (16-frame) seamless flipbook** multiplied into `emissiveMap`.
   - **Face Blinking:** Consistent grid flipbook (eyes open, half-closed, closed, expressions) stepped via UV offsets.

6. **Visual Verification:**
   Render a 3-point lit preview (front, 3/4, close-up) to confirm seam alignment, roughness response, and brick/tile scale.

## Gotchas

- **Material Drift:** Name each region's material explicitly next to its Target Map color in the prompt.
- **Scale Mismatch:** Specify real-world scale cues (e.g., "small weathered bricks, 20 rows per wall panel").
- **Island Shift:** Verify overlay alignment against the Edge Guide alpha in Python before baking into the GLB.
