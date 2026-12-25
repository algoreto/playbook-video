---
name: blender-blocking
description: When and how to block a shot in Blender before sending it to an AI video model — use it for camera moves and flying/non-human motion, never for people (they come out robotic); plain grey, exact character proportions, continuous motion, exact durations, no renders without the director's OK. Use before building any Blender scene meant as a video reference.
---

# Blender blocking

## When to use it

- **Yes**: complex camera moves, flights and chases of a non-human character (a mascot flying over racks), precise timing of where something goes.
- **No: people.** Characters animated from a Blender blocking come out **super robotic** — stiff arms, flat hands, and they copy the mannequin's shape.
  _Why:_ a dialogue shot with a full-body blocking came out stiff; a sleeping character copied the dummy's pose and shape. For people with a simple camera, use only images + a well-described prompt (see `video-prompting`).
- **Not for close details** either (a hand scanning a label) — prompting worked better than a close-up blocking.
- If you're unsure, try prompt-only first; blocking is the fallback for motion the prompt can't describe.

## How to build it

- **Plain surfaces, exact proportions.** Everything flat grey with no textures; colour only on the character and the two or three objects that must be told apart. But the character needs its **real proportions**: hat, eyes and arms measured from the reference image.
  _Why:_ replaces "the mascot is a ball". The video model copies the proportions of the blocking even when the reference image is perfect: an oversized hat and big eyes in Blender came out oversized in the video (Happy Wan, Dec 2026). Without arms in the blocking it invents long ones.
- **Measure the character once, in body radii, and reuse a script that builds it.** Compare a render with the reference image side by side before animating.
- **Hide recognisable props** (forklifts, extinguishers, signs) and don't use loud placeholder colours: a prop from Blender appeared as it was, and a violet tablet tinted the real one.
- **The camera must not pass through objects.**
  _Why:_ crossing a stack of boxes gave three black frames that the model copied as a flicker.
- **Blocking duration = shot duration**, exactly.
- **Motion continuous**: no sudden stops around cuts; ease in/out.
- **The camera moves** (dolly, push-in, arc, snap zoom). Static cameras look flat.
- Build headless with a script (versioned `build_<shot>_vN.py` → `.blend`), never on top of an approved `.blend`, never in the Blender the director has open.
- Verify with **numbers**, not renders: is the subject in frame at each key frame, is it occluded, distances. Print them.

## Rendering and spending

- **No renders, previews or contact sheets without the director's OK.** They're slow and the director prefers to review in their own viewport (camera view, Material Preview, Space to play).
- Order: build the `.blend` → tell the director it's ready (and how to open/play it) → they approve → render → only then generate the video.
  _Why:_ a blocking rendered and sent to the video model without being shown first was bad — 12 credits wasted.
- Explain Blender steps simply if the director isn't a Blender user.
