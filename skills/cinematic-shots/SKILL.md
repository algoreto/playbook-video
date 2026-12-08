---
name: cinematic-shots
description: Make AI video feel cinematic — several shots with different angles inside one generation, camera movement instead of static frames, how to cut between separate generations, reverse angles, timelapses, fast wipes and pacing. Use when planning the shot list of a scene or when a sequence feels flat or "AI-looking".
---

# Cinematic shots

## Several shots in one generation

- A single 4–8 s generation can contain **two or three shots with different angles**. Write them as timed shots:
  > Shot 1 (0–2 s): wide from behind the kitchen island; he takes out his phone and holds it flat in front of his mouth.
  > Shot 2 (2–4 s): closer, slightly rotated angle; he says "…it's been raining all week…".
  Same location, same light, same character — the cut feels like real coverage, and continuity is kept because it's one generation.
- Keep each internal shot ≥ ~1.5 s, and the dialogue inside the shot where the face is visible.

## Camera

- **Static cameras feel cheap.** Default to motion: slow push-in, dolly, drift, arc, snap zoom, a pan that follows the subject while the camera stays in place.
- Slow drift + something in the foreground/background = **parallax**, which is what sells a composited character.
- A still/low-quality first frame can be rescued: enhance it into a clean plate (Seedream), then animate a camera move over it (MAGI) — e.g. "camera pans right to left and keeps zooming in, following the mascot, camera stays in place".

## Cutting between generations

- **Two consecutive generations from the same angle never cut smoothly.** Change the angle/size between them (e.g. over-the-shoulder after a frontal).
- **Don't cut inside a shot to keep its opening** — start the shot later instead.
- Trim bad first frames (models often start with a frozen "photo" for ~0.5 s).
- No loops, ping-pong, slow motion or freeze frames to fill time — they read as fake. Speeding up a shot is fine if the director asks.
- Cut on action; cut away from a character before an awkward moment ("the less you see, the better").

## Coverage tricks that worked

- **Reverse angle** to hide a continuity break (see `locations-and-props`).
- **Timelapses** of a busy place (MAGI from a location image + worker references) to show time passing; add speed-up and slow zoom in the edit.
- **Time cards / on-screen UI** (chat bubbles, purchase orders, spreadsheets) made as motion graphics over the footage instead of generated screens — readable and controllable. Never show generated screens with text up close.
- **Exaggerated fast wipes + SFX (whooshes, clock ticks)** can carry a fast intro better than music.
- Intros: fast, ~12 s, each shot plants one problem. Cut anything slow.

## Pacing

- Write target seconds per beat in the script and keep a running total.
- Leave air after punchlines; cut silences before dialogue.
- If a sequence drags, cut whole beats rather than speeding everything.
