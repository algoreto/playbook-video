---
name: playbook-update
description: Turn a correction or a new failure into a permanent rule in the AI Video Playbook repo. Use when the director corrects the agent, rejects a generation for a reusable reason, repeats an instruction, or a model behaves differently than the playbook says — and when the user asks to "add this to the playbook".
---

# Updating the playbook

The playbook only stays useful if every lesson lands in it. A correction the director has to repeat is a bug in the playbook.

## When to trigger

- The director corrects how you worked ("don't do X", "I told you…", "you should have…").
- A generation is rejected for a reason that would apply to other projects (not just "I don't like this take").
- A rule in a skill turned out wrong or outdated (new model, new price, new limit).
- Something new worked clearly better than what the playbook says.

## What to do

1. **Finish the current task first.** Don't interrupt production to edit the repo — note the lesson and do it at a natural pause (or when asked).
2. Write the lesson as a rule (format in `CONTRIBUTING.md`):
   - **Do / never do** in one line, how to apply it in one more.
   - _Why:_ the concrete failure (model, what it did, roughly when).
3. Put it in the skill where an agent will look at the moment it matters (e.g. a mouth problem → `video-prompting` and/or `characters`). If two skills need it, write it fully in one and link from the other.
4. If it **contradicts an existing rule, replace that rule**; don't leave both.
5. Strip anything private: keys, IDs, people's names, client names, personal data. Anonymise examples.
6. Show the diff to the user. On their OK, commit on a branch `lesson/<short-name>` and open a PR (or commit to main if they prefer).

## What not to add

- One-off taste decisions for a single project.
- Guesses you haven't seen happen.
- Long stories — the rule plus a one-line why is enough.
