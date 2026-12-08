---
name: editing-and-finishing
description: Assemble and finish an AI-generated video — scripted edit (ffmpeg), clean audio, SFX, music levels, burned-in karaoke subtitles, HTML motion graphics, loudness targets, trimming bad frames, patching shots with clean plates, and what to deliver. Use when building or revising a cut.
---

# Editing and finishing

## The cut is a script

- Keep the edit as **code** (e.g. a Python script driving ffmpeg) with tables for clips, in/out points, voices, SFX, subtitles and music. Each version is reproducible and changes are diffs.
- Use **absolute paths** to tools (ffmpeg) inside scripts — relative paths break in subprocesses.
- Test changes **on the segment** that changed; render the whole film only for a version to deliver.
- **Deliver one file**: the subtitled version. No "light" versions or variants unless asked.
- Rendered videos stay out of git; sources, scripts and graphics go in.

## Every version, complete

Each delivered version includes, in the same pass:
- **Clean audio**: the video model's audio removed, except its clean dialogue (cut to the line's window and denoised).
- **SFX** on every event (see `voices-and-sound`).
- **Music** present, ducked only as much as needed under voices.
- **Motion graphics** (UI cards, chat bubbles, titles) — e.g. HyperFrames/HTML compositions rendered to video.
- **Burned-in subtitles** (karaoke style: each word fills in as it's said works well for social).
- **Loudness**: −16 LUFS integrated, true peak below −1 dBTP.
  _Why:_ delivering "just the clips joined" got immediate pushback: noise, quiet music, no graphics, no subtitles.

## Picture rules

- Only director-approved clips.
- Trim frozen/bad starting frames and duplicated frames.
- No loops, ping-pong, slow motion or freezes. Speed-ups are fine on request.
- Conform frame rates (MAGI is 25 fps).
- Upscale drafts only for review; finalise approved shots at full resolution in the generation tool.

## Patching a shot instead of regenerating

To remove a sign, an object, or text from a generated shot:
1. Grab a frame, make a **clean plate** with an image edit ("Remove the sign. Keep everything else exactly the same").
2. Composite the plate back **only where needed** with a mask (and a silhouette mask for anything passing in front).
3. Match it to the footage: **grain, colour, slight blur, and motion tracking** if the camera moves.
   _Why:_ a plate pasted without grain/colour/tracking looked like "an invisible box" floating in the shot.

## Graphics over generated footage

- Screens, chats, spreadsheets and messages are **graphics**, not generated content — legible and controllable.
- Keep a consistent card style; animate in/out with the cut (sent/received effects, labels like "via ChatGPT").
- Lines/connectors across the frame look bad — keep graphic elements clean and horizontal/aligned.
