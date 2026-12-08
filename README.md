# AI Video Playbook

Field-tested rules for making short films and ads with AI video tools (Higgsfield: Seedance, MAGI, Soul, Seedream, GPT Image; ElevenLabs; Blender; ffmpeg + HTML motion graphics), packaged as **Claude Code skills**.

Every rule here came from a real production: a shot that failed, credits that were wasted, or a director's correction. Each one says **what to do** and **why** (the failure behind it), so an agent can apply it without the director having to explain it again.

## Skills

| Skill | Use it when… |
|---|---|
| [`video-production-workflow`](skills/video-production-workflow/SKILL.md) | Starting or running any video project: order of work, approval gates, credits, handoffs. **Start here.** |
| [`characters`](skills/characters/SKILL.md) | Creating people or mascots that must stay consistent across shots (character sheets, smiles, heights). |
| [`locations-and-props`](skills/locations-and-props/SKILL.md) | Creating scenarios and objects. The golden rule: locations, props and people are always generated separately. |
| [`higgsfield-models`](skills/higgsfield-models/SKILL.md) | Choosing a model (image or video), approximate costs, and MCP/API quirks. |
| [`video-prompting`](skills/video-prompting/SKILL.md) | Writing the prompt for a video shot: references, dialogue, rules that stop the model inventing things. |
| [`cinematic-shots`](skills/cinematic-shots/SKILL.md) | Making it feel like film: several shots/angles in one generation, camera movement, cutting between generations. |
| [`blender-blocking`](skills/blender-blocking/SKILL.md) | Deciding whether to block a shot in Blender first, and how to do it without wasting time or credits. |
| [`voices-and-sound`](skills/voices-and-sound/SKILL.md) | Voices (ElevenLabs, voice references for the video model), sound effects and music. |
| [`editing-and-finishing`](skills/editing-and-finishing/SKILL.md) | Assembling the cut: audio clean-up, SFX, music, subtitles, motion graphics, loudness, patching shots. |
| [`playbook-update`](skills/playbook-update/SKILL.md) | The director corrects you or something fails in a new way → turn it into a rule in this repo. |

## Install

Clone the repo and copy the skills into your user or project skills folder:

```bash
git clone https://github.com/carlosmatac/ai-video-playbook.git
cp -r ai-video-playbook/skills/* ~/.claude/skills/          # all projects
cp -r ai-video-playbook/skills/* <your-project>/.claude/skills/   # one project
```

Then just work normally: Claude loads the skill that matches the task (e.g. "make a character sheet of this person", "write the prompt for shot 3").

## Keep it alive

This repo is meant to grow. When the director corrects the agent, or a model starts behaving differently, the `playbook-update` skill writes the lesson down in the right skill and opens a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

Model names, prices and limits change often: anything marked _(as of …)_ should be checked against the live tool before trusting it.
