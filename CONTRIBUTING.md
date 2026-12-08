# Contributing

Every rule in this playbook should be something that **actually happened**: a failed generation, wasted credits, or a correction from the person directing the video.

## Format of a rule

Add it to the skill it belongs to, under the right heading, as a bullet:

```markdown
- **Do X / never do Y.** One or two lines on how to apply it.
  _Why:_ what failed when we didn't (model, what it did wrong, date if useful).
```

- Write the rule as an instruction, not as a story.
- Keep the _Why_ short but concrete: it is what lets an agent judge edge cases.
- If a new rule contradicts an old one, **replace** the old one (and say in the _Why_ what changed). Don't leave both.
- Mark anything that depends on a model version or a price with _(as of Month YYYY)_.

## What not to add

- API keys, voice IDs, job/media IDs, workspace IDs, personal data, client names. Anonymise examples ("the mascot", "the founder").
- Project-specific decisions that are not reusable (e.g. "the film's intro is 12 s").
- Rules you have not seen fail or work yourself.

## Process

1. Branch: `lesson/<short-name>`.
2. Edit the skill(s). If it is a whole new area, create `skills/<name>/SKILL.md` with the same frontmatter shape and add it to the table in `README.md`.
3. Open a PR with: what happened, the rule, and which skill it goes in.
