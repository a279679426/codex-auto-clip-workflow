# Codex Auto-Clip Workflow

[简体中文](README.md) · **English** · [Project details](https://a279679426.github.io/en/codex-auto-clip-workflow.html)

## How do I turn a shot list into a CapCut draft with Codex and my own clips?

Plan repeatable short-form edits. Map shot lengths, select footage from your library, then align narration and captions before preparing an editable Jianying draft.

```mermaid
flowchart LR
  A["Shot timing"] --> B["Clip matching"] --> C["Captions and voice"] --> D["Draft review"]
```

## Quick start

Open `SKILL.md` in a compatible agent. Fill in the project template with your media directory, output format and acceptance criteria.

Try this brief. “Use only these three product clips. Plan a 15-second vertical cut with start times, end times and source filenames. Wait for my review.”

## Usage notes

Checked the skill name, description and two reference files. Editing and CapCut import remain untested.

The repository provides instructions, templates and prompts. Cutting, voice production and draft export depend on local FFmpeg, a speech service and a compatible editor.

## Files and resources

[SKILL.md](SKILL.md) · [references/agents-md-template.md](references/agents-md-template.md) · [references/prompts.md](references/prompts.md) · [Credits](NOTICE.txt)
