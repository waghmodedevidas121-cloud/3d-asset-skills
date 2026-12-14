---
name: blender-by-parts
description: Build a detailed 3D object in headless Blender from a file of numbers, with a team of agents - a lead that never models, one builder per section each owning one Python file, fresh inspectors who check the numbers, and fresh blind judges who compare the result with a reference. Covers the concept gallery, flat views, the parts file, the look pass, the build, the assembly check, blind judging and rendering final frames on rented GPUs. Use when someone wants Claude to model something substantial in Blender (a machine, a product, a vehicle, a prop), wants a film or turntable of it, or says "build this in Blender", "model this with agents", or names this skill. Not for a quick single object (just script it) and not for taking a finished model to a web page (that is blender-to-web).
---
# Blender by parts

Nobody models anything by hand. You write down what the object is, in numbers, and a team of agents builds it in Blender from that file. Every step is a checkpoint where a mistake is cheap: first in a picture, then in a file of numbers, long before a render.

Three rules carry the whole method:

1. **The parts file is the source of truth.** Where a picture or a brief disagrees with `parts.json`, the file wins.
2. **The lead never models.** It writes the file, the rules and the briefs, runs the checks and reads the numbers.
3. **Nobody marks their own work.** Builders report facts. Fresh agents who built nothing check and judge.

You are the lead when you run this skill.

## What you need

- Blender 5.x (written and tested on 5.2.1), run with no window. Python 3 with Pillow. ffmpeg if the reference is a video.
- An image generator for the gallery and flat views (any; skip the gallery if the owner already has a design drawn).
- Subagents: one per section builder, and fresh ones for every inspection. Put the lead on the strongest model you have; builders and judges can run a tier below at high effort.
- Blender know-how for the installed version, if you have a skill pack for it: point builders at it. This skill is the method, not a Blender manual.
- Optional: rented GPUs for the final frames (`references/farm.md`).

## The steps

1. **Gallery:** Eight concept images of the same idea, same camera, light and level of detail, one big idea changed per image. No text, no logos. Recommend the one easiest to build from measurable parts.
2. **Flat views:** Orthographic front, side, top, rear, and close-ups of the busiest areas from the picked concept.
3. **The parts file:** Write `parts.json` with overall size, stations along the main axis, per-section envelopes, items, attachments, and `interfaces`. Run `python tools/envelope_check.py`.
4. **The parts inspector:** Fresh agent checks `parts.json` by arithmetic before any building starts.
5. **Rules and the pass rule:** Fill in `RULES.md` and `SCORE.md` before round 1.
6. **The look pass, on a stand-in:** Stand-in (`parts/05_standin.py`), set, light, and camera rendered at draft quality to lock mood and color first.
7. **Build:** One builder per section, each owning one Python file (`parts/NN_name.py`), previewing via `tools/bl.py`.
8. **Assembly check by numbers:** Run `tools/assembly_check.py` to catch envelope escapes, overlaps, open attachments, and floating objects.
9. **Blind rounds:** Render draft frames, build A/B sheets via `tools/blind_sheet.py`, and run fresh blind judges against `SCORE.md`.
10. **Final frames:** Time one frame at final quality, estimate cost, confirm with owner, render locally or on rented GPUs, and re-run Check A and blind check.
11. **Hand over:** Report passes, failures, known flaws, spend, and next steps plainly.
