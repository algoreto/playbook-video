---
name: voices-and-sound
description: Voices, sound effects and music for AI video — voice references for the video model (clean, 10–12 s), ElevenLabs takes (whole phrases, v2 vs v3, speech-to-speech), fixing a bad line, SFX placed on the exact frame, and how to brief music (Suno/ElevenLabs) or drop it. Use when generating or choosing any voice, sound effect or music.
---

# Voices and sound

## Voices of real people inside the video model

- Pass a **voice reference audio** per speaking character (`audio_references`) and assign it to that character in every line of the prompt.
- **The reference must be 10–12 s of clean real speech.**
  _Why:_ with 2.7 s of reference, the models gave the person a voice that wasn't theirs. A 12 s clip of their real voice fixed it.
- Clean real recordings before uploading: denoise (DeepFilterNet works best; ffmpeg `highpass` + `afftdn` + `agate` + `loudnorm` as fallback), cut to the clearest continuous stretch.
- If the video model mispronounces a word (e.g. a brand name), keep the picture and replace that line with a voice clone in the edit.

## ElevenLabs (narration, mascot, clones)

- **Generate the whole phrase in one go, unprocessed.** Chopping, stretching (rubberband) or filtering makes it sound "terrible". Trimming pauses between words is fine.
- **Always deliver several takes as files and let the director choose by ear** before editing. One file per line.
- Model choice:
  - `eleven_multilingual_v2` — keeps timbre; deeper/more serious. Use for final takes of a fixed character voice. For emotion, add unspoken context (`previous_text` / `next_text`).
  - `eleven_v3` — expressive with tags (`[tired, soft voice, reading aloud what he types]`, `[sighs]`), **but it changes the timbre** — "it's a different voice". Either accept it for one-off lines, or generate the performance in v3 and convert it to the target voice with speech-to-speech.
  - Emotion tags can also change the timbre of a clone — test without tags first.
- **Write numbers in words** ("four thousand one hundred twelve").
- Written interjections ("Hhhh", "Ugh") don't work well.
- Voices sit in the **foreground**, all at the same level (~−15 LUFS before the mix), dry — no room/filter unless the scene needs it (a voice behind glass).
- **Fixing one bad word/line**: paste, word by word, the audio from another take at the start of the mouth movement, without stretching, with ~15 ms crossfades.
- Mascot/AI voice: generate in ElevenLabs and add in the edit, not in the video model.
- Keep API keys in an env file; never print them. Don't delete voices from the account.

## Sound effects

- Generate SFX (ElevenLabs sound generation) per event and **place them on the exact frame of the visual event** (measure frame by frame).
- **Every visible action needs a sound** (a chair creak when someone sits up, a door slam, typing). Missing sounds feel "empty" even if nobody can say why.
- Prefer event SFX over continuous ambience beds; if you use room tone, keep it low.
- Strip the video model's own audio (background noise) — keep only its clean dialogue.

## Music

- Music is the hardest thing to get right with a director. **Give 3 options** as files, plus a "heard in place" version (e.g. through a warehouse PA: band-pass + reverb) so they judge it in context.
- **Music prompts must be specific per second**: tempo/BPM, instrumentation, and a timeline ("0–4 s ticking clock only; 4.0 s hit; 4–8 s…") aligned to the cut. Generic mood prompts get rejected.
- Diegetic music (radio, PA) should start **already playing** (enter mid-song), and sound muffled behind walls/glass.
- **Sometimes no music is better**: a fast intro with exaggerated wipes, whooshes and a clock tick worked better than any music track.
- Check the music licence: tracks made on a free plan may not allow commercial use, and upgrading later isn't retroactive.
