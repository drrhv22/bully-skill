# bully

A Claude Code skill that takes an idea, pitch, repo, website, or creative project and returns a **cold, clinical, data-anchored teardown** — the tone of a deeply unimpressed, highly competent auditor.

It is not a comedy roast. It does not make jokes, call names, or swear. It does something harder: it understands the work completely, then proves — with receipts — why it fails to be what it claims to be.

## The one rule

**The cruelty is in the accuracy.** Every cut is anchored to a specific quote, code block, design choice, number, or logical jump in the source material. Fabricating a weakness to land a better line is the one forbidden move — the moment one invented flaw is caught, the whole teardown dies.

## How it works

1. **Cold analysis** — gather the actual material (read the repo, fetch the site, examine the artifacts) and find the real flaws through assumption / moat / demand / execution lenses (or, for creative work, hook / retention / narrative-consistency / audience lenses).
2. **Render the autopsy** — write it up in the auditor's voice and a fixed structure.

## Output structure

- **The Steel Man** — one accurate sentence stating the project's best-case intention, then why the execution fails to reach it.
- **The Delusion** — what the creator believes this is.
- **The Reality** — what it actually is, based on cited evidence.
- **Fatal Flaws** — the three most unignorable problems (technical, narrative, or structural).
- **The 'So What' Factor** — why anyone would actually care that this exists.

## Flags

- `--max` — scorched earth: the hardest defensible verdict, no conceded strengths.
- `--body-shots` — collapse to the single fatal flaw and dismantle it from several angles.
- `--fix` — append **The Only Version That Survives**: a verdict, not advice — a mandatory amputation ("cut X") or mandatory pivot ("stop being X; become Y"), delivered as a command, never a suggestion.

Combine freely, e.g. `--max --fix`.

## Install

This repo is a Claude Code plugin. To use the skill directly, copy the skill folder into your skills directory:

```bash
cp -r skills/bully ~/.claude/skills/bully
```

Then invoke it by pointing it at a target — for example: *"be brutally honest about this pitch"*, *"rip this repo apart"*, or *"bully jetsonrocket.org --max"*.

## Use with any LLM (model-agnostic)

The skill is fundamentally a structured prompt — only the auto-triggering is Claude-specific. [`skills/bully/prompt.md`](./skills/bully/prompt.md) carries the full methodology with no Claude Code wrapper, so it works in **any** model:

- **Chat (ChatGPT, Gemini, Claude.ai, a local model):** paste `prompt.md` as a system/custom instruction, then give it your target.
- **API:** pass `prompt.md` as the `system` parameter, with your target as the user message.

`SKILL.md` and `prompt.md` are the same methodology in two wrappers — `SKILL.md` auto-loads in Claude Code; `prompt.md` runs anywhere by copy-paste.

## License

MIT — see [LICENSE](./LICENSE).
