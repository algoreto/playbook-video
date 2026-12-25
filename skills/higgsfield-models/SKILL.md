---
name: higgsfield-models
description: Which Higgsfield image and video model to use for what (Happy Wan, Seedance, MAGI, Muse, Soul, Seedream, GPT Image, Nano Banana), approximate credit costs, and MCP/API quirks (Elements, image/audio references, upload flow, reference-video limits). Use when choosing a model, estimating cost, or calling the Higgsfield MCP.
---

# Higgsfield models

> Prices and model names change. Values here are _(as of Dec 2026)_; confirm with the cost-estimate tool before launching and tell the director the number.

## Video models

| Model | Best for | Weak at | ≈ Cost |
|---|---|---|---|
| **Seedance 2.5** (`omni_reference`) | People talking (lip sync with audio references), dialogue scenes, several shots in one generation | Invents things: doors, props, says a line twice, relocates characters out of view | ~3 cr/s in draft (480p); 4 s ≈ 12 cr |
| **MAGI-2** | Integrating a character/mascot into a real place (scale, shadow, light), timelapses, camera moves over a still plate | Faces talking; can't combine `start_image` with other references | ~2.5 cr/s (4 s ≈ 10 cr) at 1080p, 25 fps |
| **Happy Wan** (`happy_wan`) | A mascot flying or being chased, complex cameras guided by a Blender blocking; keeps the shape of the character and the place. 2–45 s, up to 1080p | No drafts and no seed: the 1080p is a **new take**, check it again in full. Start/end image can't be combined with references | 1 / 2 / 4 cr/s at 480p / 720p / 1080p |
| **Muse Video 2.0** (`muse_video_2_0`) | People, expressions and feelings (the director's view, not tested in this playbook yet) | A mascot with a Blender blocking: copies the motion exactly but also the look of the blocking, deformed the body and once gave it two hats. 720p only, 4–30 s | 1 cr/s |

- **Happy Wan for a mascot in motion, MAGI for a mascot in a still place, Seedance for people talking.**
  _Why:_ the mascot shots of a film were redone with Happy Wan and the director preferred them to the Seedance ones (Dec 2026).
- Explore at 480p (Seedance draft, or Happy Wan at 480p, ~6 min); finalise only approved shots. Happy Wan takes 11–25 min at 1080p.
- **Finalise Seedance drafts within 7 days.**
  _Why:_ nine approved drafts had expired and could only be regenerated as new takes.
- MAGI outputs at 25 fps — conform to the edit's frame rate.

## Image models

| Model | Use it for | Avoid it for |
|---|---|---|
| **GPT Image** (2.x, medium, 2k) | Editing real photos while keeping identity (character sheets view by view); reverse angles from a frame; clean edits | — (~1.75 cr; low/1k ≈ 0.25 cr) |
| **Seedream** (5.x) | Locations, clean-up edits ("Remove X, keep everything else exactly the same"), enhancing a low-quality frame into a clean plate, multi-panel sheets of invented people | Faces of real people beyond the front view (~3.5 cr) |
| **Soul / Soul Cinema** | Cinematic empty locations | Faces without a trained Soul ID; via MCP it needs a prompt and darkens/reinterprets |
| **Nano Banana** | Small props | Real faces (ages and rounds them) |

## MCP / API quirks

- **Elements (`<<<element_id>>>`) don't resolve with seedance_2_5 via the MCP** (422 "requires at least one reference media item"). Pass the Element's images as `image_references` and cite them in the prompt as `<<<image_1>>>`, `<<<image_2>>>`…; audios as `audio_references` → `<<<audio_1>>>`.
- In the web UI / for humans, attached images are cited as `@image1`, `@image2`; Elements as `@char_…`, `@loc_…`, `@prop_…` — always the **exact** Element name.
- **Upload flow** for local files: `media_upload` → HTTP PUT the bytes to the returned URL (header `If-None-Match: *`) → `media_confirm`. Then use the media id.
- **Reference videos must be 2–30 s.** Pad a shorter clip (ffmpeg `tpad`) if you must use one — but see `video-prompting`: you almost never should.
- Seedance accepts up to 3 audio references and ~15 s of audio in total; MAGI up to ~30 s.
- Elements are workspace-wide and can't be deleted via the API — delete duplicates in the web UI, and keep a "do not use" list in the handoff.
- Generations can't be cancelled. Batch independent jobs and wait once.
