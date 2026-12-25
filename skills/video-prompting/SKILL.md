---
name: video-prompting
description: Write prompts for AI video shots (Happy Wan, Seedance, MAGI) that the model actually obeys — references only, no video references, hard rules up front, fixed positions, dialogue that fits the time, mouths, screens and lasers, and the scale/place/life blocks that integrate a mascot into a real location. Use when writing or fixing the prompt of any video generation.
---

# Video prompting

## Inputs

- **Only reference what exists in the reference images.** Location + characters + props are passed as images; the prompt describes action, camera and timing. Any object not in a reference will be invented badly.
- **NEVER pass a video as reference to generate a video** (`video_references`). The model copies everything: framing, the mascot's size, even the dialogue.
  _Why:_ a shot regenerated with the original as video reference said the old line again; a factory shot copied the old size of the mascot. To change a line, regenerate from images, or keep the shot and replace the audio in the edit.
- Exception: a Blender blocking as video reference for **non-human motion** (a flying mascot, complex camera). See `blender-blocking`. Never for people.
- **If a shot already worked, start from THAT prompt and change only what's needed.** Rewriting it from scratch loses what made it work.
  _Why:_ a rewritten corridor shot stood still for 4.5 s, skipped the corridor and turned a tablet into a flashlight.
- **Few references: 2–4 images plus the blocking.** Never pass two versions of the same character (with and without a hat): describe the difference in words.
  _Why:_ with five images, two of them of the same mascot, it came out deformed.
- Keep prompts short and visual. **No lens specs** ("spherical 32mm") — they don't help and clutter.

## Make the model obey: rules first

- Put the one thing that must not fail **at the top** as a rule, and repeat it in a CONSTRAINTS block at the end:
  > THE ONE RULE OF THIS SHOT: the scanner only ever scans BARCODES. The red line appears ONLY ON the white label, a few cm from the scanner. No beam in the air.
- **Fix positions explicitly** when a character could be hidden by the camera — otherwise the model moves them into view:
  > MARK HAS ONE FIXED PLACE AND NEVER LEAVES IT. Left to right on the desk: lamp, monitor, Mark. If the camera hides him, he stays hidden.
  plus "the camera stays at standing height, never goes down".
- Describe the **real** mechanism, not the effect: a handheld scanner is "pressed a few cm from the label, a short red line on the label", never "laser".
- **No light coming out of tablets/laptops/phones** — it becomes a flashlight. Write "faint soft glow on the face, no beam". Never ask for light from a screen.
- Avoid "day"/"night" where light is artificial; describe light sources.

## People

- **Simple camera + people → no blocking video.** The framing comes from the location image; describe the acting: "relaxed, tired, natural body language, no stiff poses".
  _Why:_ with a Blender blocking as reference, characters moved robotically and one copied the mannequin's shape.
- **Mouths**: "small natural mouth movements, never a wide round open mouth". If there's no real-smile reference: "no smile, face relaxed and natural".
- **Dialogue must fit with room to spare.** Put the exact line in quotes, assign it to the character and its audio reference, and give its time window:
  > 1.3–1.9 s Mark says "Hey ChatGPT," (voice <<<audio_1>>>).
  Fewer words than you think. Someone typing speaks *at typing speed*, word by word with pauses.
- Assign **each voice reference to its character in every line**. See `voices-and-sound`.
- State heights when two people share the frame.

## A mascot in motion (Happy Wan + Blender blocking)

- **Say what the blocking is for**: "grey blocking for camera positions, timing and flight path only. Everything grey is only a volume: render it as the real racks and boxes of <<<image_1>>>. Ignore its colours, materials and simple shapes."
- **Add a PROPORTIONS OF THE CHARACTER block** with measurable ratios: "each eye is one sixth of the body height and keeps that size all the time; the brim is as wide as the body, never wider".
- **Surprise goes in the hop and the arms, not in the eyes.**
  _Why:_ asking for wider eyes made them huge for the rest of the shot.
- **Add THE ONE RULE OF THE PLACE**: one single, continuous place that never changes while the camera moves.
  _Why:_ a wall with a door turned into shelves halfway through a chase.
- **If the logo is only on the front, write it**: "the back of the hat is plain, no logo". A multi-view sheet alone didn't always prevent it.

## Integrating a mascot / small character in a still place (MAGI works best)

Write one block per topic:

- **SCALE AND PLACE** — real size in cm ("body ~30 cm, like a basketball, about two boxes tall"), max 1/5 of frame height, where exactly (next to what, how high, how many metres from camera), its **shadow on the floor**, the location's light on it (backlight, half in sun), reflections, same focus and grain as the background.
- **LIFE IN THE BACKGROUND** — read the location image and list what would move there: small distant workers, forklifts, palm trees, birds, cranes, dust in the light. You can ask for people in the background (and give worker references if you don't want the same person repeated — "nobody wears blue overalls").
- **CAMERA** — medium-wide; very slow drift or push-in so there's parallax.
  _Why:_ the first attempts looked like a sticker on a photo — oversized, floating, dead background. These blocks fixed it ("this is very very good").
- In tight locations the character still comes out big → ask for the camera further back.
- Mascot voice is added in the edit (ElevenLabs), not in the video model — the model hallucinates mouths and words. While it "speaks", its glow/eyes stay **steady**, no flicker.

## After generating

- Zoom-check faces, mouths, hands, positions and continuity before proposing. See `video-production-workflow` §3.
