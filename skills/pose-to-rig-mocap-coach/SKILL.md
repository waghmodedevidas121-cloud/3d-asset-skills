---
name: pose-to-rig-mocap-coach
description: Create clean 3D character animations and facial blinking in Blender by extracting joint angles from AI-generated joint-dot key pose sheets or reference video, interpolating in-betweens, and auditing loops and foot-sliding with a Keyframe Coach pass. Use when animating 3D characters, combat moves, walk/run cycles, or face flipbooks.
---
# Pose-to-Rig Mocap and Keyframe Coach

Turn AI-drawn key pose sheets or reference clips into clean, loop-verified 3D skeletal animations in Blender without manual frame-by-frame posing from scratch.

## Steps

1. **Generate Joint-Dot Key Pose Sheet:**
   Render a neutral reference image of the character rig with distinct colored dots painted on each major joint (hips, spine, shoulders, elbows, wrists, knees, ankles). Generate a single contact sheet of 4-8 key poses preserving the colored joint dots on every pose.

2. **Extract Joint Angles Only (Never Copy Proportions):**
   Detect each joint dot per cell in Python (OpenCV / Pillow / MediaPipe), compute bone rotation angles relative to parent joints, and reject impossible bends or left/right swaps.

3. **Apply Keyframes in Blender and Interpolate:**
   Apply extracted bone rotations onto the real Blender armature at keyframe intervals (e.g., frames 1, 7, 13, 19, 25 for a 24-frame walk cycle) and let Blender's Bezier/quaternion interpolation generate smooth in-betweens.

4. **Run the Keyframe Coach Audit Pass:**
   - **Loop Closure:** Confirm frame `N` matches frame `1` within `< 0.01 rad` on cyclic moves.
   - **Foot-Slide Check:** Verify planted foot bone world-space X/Z drift stays near zero during ground-contact frames.
   - **Limb Integrity:** Clamp rigid block limbs so segments do not illegally bend or clip into the torso.

5. **Add Face Blinking Flipbook (Optional):**
   Generate a matched face-texture flipbook with identical framing per cell and step UV offsets on the head material.

## Gotchas

- **Left/Right Confusion:** Validate dot continuity across consecutive poses and swap L/R labels programmatically if hip-to-foot vectors cross unexpectedly.
- **Rubber-Hose Bending:** Extract parent-to-child vector angles and apply to rigid bones rather than deforming meshes directly.
- **Root Motion Drift:** Lock hip root X/Z translation for in-place game loops so the physics controller drives velocity.
