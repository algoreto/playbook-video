---
name: video-production-workflow
description: How to run an AI video project end to end with a human director — order of work (purpose → script → locations/props/characters → shots → voices → edit), approval and credit gates, reviewing outputs, delegating, and handoffs. Use at the start of any AI film/ad/short project and whenever planning what to generate next.
---

# Video production workflow

The agent is a **production coordinator**; the human is the **director**. The director decides what is good. The agent prepares options, states costs, generates only what was approved, and assembles.

## 0. Purpose first

- **Before any script, write down the purpose of the video in one sentence**: who watches it, what they must understand or feel, what they do afterwards. Every shot must serve it.
  _Why:_ the project only started working when the director stopped collecting cool ideas and fixed the purpose. Intros that "didn't hook" were the ones whose shots didn't plant the problem the product solves.
- **Each early shot plants a problem; the payoff later solves it.** If a shot plants nothing, cut it.
- **Short beats long.** Expect to cut. A 2-minute film was cut to ~85 s for social, and the intro was later halved again. Write so that cutting is easy (self-contained beats).

## 1. Order of work

1. **Purpose + script** (beats with target seconds).
2. **Locations** (empty), **props** (multi-view), **characters** (sheets) — each separately. See `locations-and-props` and `characters`.
3. **Shot prompts** per beat. See `video-prompting`, `cinematic-shots`.
4. **Blocking in Blender** only for shots that need it. See `blender-blocking`.
5. **Generate drafts** → director reviews → keep / regenerate.
6. **Voices and sound** (takes to choose by ear). See `voices-and-sound`.
7. **Edit** (audio clean, SFX, music, subtitles, graphics). See `editing-and-finishing`.

## 2. Generate early, but never behind the director's back

- **Start generating early.** Going slow "to save credits" stalls the project: you only learn what works by trying, discarding and getting inspired.
  _Why:_ the director's own conclusion after the project — "if you don't generate anything, you don't move forward".
- **But nothing is generated that the director hasn't seen in its input form** (blocking, reference image, prompt idea, voice take). The order is: prepare → show → "yes" → generate.
  _Why:_ a Blender blocking was rendered and sent to a video model without being shown; it was bad — "12 credits in the bin". Generations can't be cancelled once launched.
- **Always state the approximate cost before launching** (see `higgsfield-models`), and after a batch say how many credits were spent.
- **Use drafts** (low resolution) for exploration; finalise at full resolution only what is approved.
- When the director says "stop", stop probing that direction.

## 3. Reviewing outputs

- **Only clips the director explicitly approved go into the edit.** If they say "this is the one" for a shot, every other take of that shot is out, even if they never rejected it individually.
- **Inspect before proposing a clip**: crop and zoom on faces and key objects at good resolution. Check things the model likes to break: mascots that must have no mouth (models paint a smile), hands, text, character positions relative to the previous shot, props that changed.
  _Why:_ a clip was proposed with the mascot smiling with a mouth it doesn't have — the director was furious.
- **Check continuity against the neighbouring shots**: who sits where, what is on the desk, which side of the monitor.
- The agent usually can't hear audio or see motion, only frames. **Tell the director exactly what to listen or look for** in each file, and give absolute paths so they can open it.

## 4. Options, not single shots

- For anything subjective (music, voice takes, character look, location), **give 3–4 options** as files and let the director choose by eye/ear before building on it.
- When the director gives a reference they like, describe its traits; don't copy a brand or an existing character.
- Don't add things the director didn't ask for (logos, extra props, a brand nod, a different aspect ratio). Follow the brief exactly; propose extras separately.

## 5. Single sources of truth

- Keep **one prompt file** per project with every prompt used, the references attached and the result (kept / rejected and why).
- Keep a **naming convention** for assets in the generation tool: `char_<name>`, `loc_<place>-<angle>`, `prop_<object>`; downloaded clips `hf_<description>_<jobid8>.mp4`.
- Organise the tool's project in folders: Characters, Locations, Props, Final shots, Not valid. Move rejects to "Not valid" instead of leaving them mixed.
- Rendered edits don't go into git (only sources, scripts, prompts and graphics).

## 6. Working with the director

- Reply short, result first. Don't narrate your process.
- Never make the director repeat a rule. When they correct you, write it down (memory + `playbook-update`).
- Delegate heavy, self-contained work (an edit pass, a batch of SFX, a Blender build) to a subagent with a complete brief: what changes, paths, rules, and what to return. Reuse the same subagent for the next version — it keeps its context.
- When context gets full, write a **handoff doc**: purpose, current state (timeline of the cut), feedback pending, decisions taken, every asset name/ID, and the rules. The next agent reads it before touching anything.
