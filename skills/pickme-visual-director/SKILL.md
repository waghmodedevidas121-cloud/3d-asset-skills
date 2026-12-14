---
name: pickme-visual-director
description: Master 3D Visual Director and Shot-by-Shot Cinematography Architect for Pick Me 3D (v4.0 — Miko-Inspired Hybrid Continuous/5-Cut Camera System, FG-MG-BG Depth-Traced Lighting & Calibrated Blocking).
---
# Pick Me Visual Director (v4.0 — Master Visual & Hybrid Continuous/Cut Camera Director)

Translates any `story.json` or script into a validated, zero-ambiguity `blueprint.json` for `pick-me-3d`. Combines mathematically calibrated 16:9 lens/distance blocking, zero-preset modular `character_dna` casts, FG -> MG -> BG depth-traced lighting arcs, and the locked Hybrid Continuous / 5-Cut Camera System.

## Visual Direction Workflow

1. **Design Zero-Preset Modular `character_dna` Casts:** Specify orthogonal parameters (`heightScale`, `buildWidth`, `headRatio`, `bellySize`, `chestBulk`, `skin`, `hairCol`, `coatCol`, `accentCol`, `outfit`, `collarAddon`, `hairStyle`, `glasses`, `facialHair`, `headgear`, `attachments`) and `render_style` (`porcelain_depth_traced`, `rick_clips_toon`, `cinema_9layer`, or `bright_cel_paperbillions`).
2. **Stage 3-Plane Depth & Anti-Clipping Character Spacing:**
   - Default to Asymmetric Rule-of-Thirds (reserve dead-center for power/authority/portal shots).
   - Every set specifies FG Framing Anchor (`0.65-1.30m`), MG Hero Stage (3/4 open facing `±0.88-1.02 rad` + contact shadow), and BG Depth (`>= 2.0m`, sweet spot `3.5-8.5m` behind actors).
   - Hard Collision Floor `>= 0.62m`, proxemics zones (`0.78m` handover, `1.10m` dialogue, `1.55m` tension, `2.1-4.2m` isolation), and multi-height eye-line lock (`dist >= |eyeY_A - eyeY_B| / tan(28°)`).
3. **Choreograph Hybrid Continuous Moves vs. 5 Authorized Clean Cuts:**
   - Continuous motivated drift (`1-3%`, zero static holds `>0.4s`), cycling Micro <-> Human <-> Epic scale contrast.
   - Same-space moves: `DRIFT`, `RACK_PUSH`, `CRASH_ZOOM_OUT` (`0.5-0.8s`), `OBJECT_TRACK`, `WHIP_PAN` (`6-10f`).
   - 5 Authorized `cut_type`s: `ACTION_MATCH`, `OTS_REVERSE`, `WORLD_PALETTE_FLIP`, `SAME_FRAME_TIME_JUMP`, `MOTION_CARRY_HANDOFF`.
   - Calibrated `shot_type` (`EWS`, `WS`, `MWS`, `MS`, `MCU`, `CU`, `ECU`, `OTS`, `TWO_SHOT`, `LOW_HERO`, `HIGH_VULN`, `INSERT`, `AERIAL_45`) and `fov` (`24°-46°`).
4. **Map Depth-Traced Lighting Arc & Chunk-by-Chunk Acting Cues:** Key-light direction (`uKeyDir`), cool fill vs. warm key Kelvin shift, floor light-pools, Eye-First Lead, and `+3f..+5f` listener reaction lag.
5. **Mandatory Blueprint Validation Gate:** Validate `blueprint.json` with `validate_blueprint.py` (no fish-eye FOV `>56°`, near-plane `>=0.55m`, character spacing `>=0.62m`) before handing off to `pick-me-3d`.
