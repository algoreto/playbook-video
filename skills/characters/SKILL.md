---
name: characters
description: Create consistent characters (real people from photos, or mascots) for AI video — character sheets view by view, real smiles, heights, which image models keep the face and which don't, and how to reference them in video prompts. Use whenever a person or mascot must look the same across several AI-generated shots.
---

# Characters

A character is generated **alone** (no location, no props) as a **sheet**, and is only combined with a location inside the video prompt. See `locations-and-props` for the golden rule.

## Real people (from photos)

- **Edit each real photo, one by one, with GPT Image** (edit mode, one photo in → same photo out). Prompt:
  > Edit this photo. Keep the man exactly as he is — face, hair, clothes, pose. Change only the background (plain light gray) and make the light soft and even.
  Result is almost a copy of the real person. Cheap (low quality, 1k, 1:1 is enough for this step).
  _Why:_ every "generate a sheet of this person" approach drifted; view-by-view edits of real photos were the only thing the director said "looks like them".
- **Assemble the final sheet locally** (ffmpeg/ImageMagick, no model): 4–6 face views (front, both 3/4, profiles, close-up) + full body front and back, on one image. One sheet = close-up + full body together.
- **Include the person's REAL SMILE** (one or two smiling photos) in the sheet.
  _Why:_ without a real smile reference, the video model invented the teeth and mouth and deformed the face whenever the character laughed or spoke.
- If you have no smiling reference for someone, **ask the video model for "no smile, face relaxed and natural"** in every prompt.
- **What does NOT work for faces** _(as of Nov 2026)_:
  - Soul (without a trained Soul ID) — doesn't keep the face.
  - Nano Banana Pro — ages and rounds faces.
  - Seedream — only gets the front view right.
  - Describing the face in long text — the text overrides the photos. Let the images speak.

## Mascots / invented characters

- Keep the design **ultra simple** (blob shape, characteristic eyes). Simple shapes survive video models; detailed logos and small text don't.
- Write the **traits that must never change** in one line and repeat it in every prompt (e.g. "sky-blue round body, yellow hard hat, dark vertical pill-shaped eyes, NO MOUTH").
- **A mascot without a mouth will get one painted on** by some models. Say "no mouth" explicitly and check every clip zoomed-in before proposing it.
- If a multi-view sheet of an invented character gets rejected (copyright filters can trigger), use **one clean front image** as the Element.
- Don't put brand/logo cues into the character unless the director asks for them.

## Scale and heights

- **State heights in every prompt where two characters appear** ("A ≈ 1.75 m, B ≈ 1.90 m, B is about 15 cm taller"). Otherwise the model makes them the same size.
- For small characters, give real-world size in cm and compare with objects in the scene (see `video-prompting` → integration blocks).

## Naming and use

- Name Elements `char_<name>` (lowercase, hyphens). When you recreate a character, make a new name (`char_<name>-new`) and mark the old one as "do not use" in the handoff — the old one will keep appearing in lists.
- In prompts, **name the character and give a short visual description** next to the reference ("Mark — curly dark hair, grey half-zip sweater"), so the model knows which reference is who.
- Each character speaking gets its own voice reference (see `voices-and-sound`).
