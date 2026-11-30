# Context in layers

**Core principle: context is everything.** The model is the same for everyone. What makes the output yours is the context you give it. Structure that context in layers so the model focuses on what matters.

Each layer is a plain markdown (`.md`) file. The model reads each layer on top of the one below. Stable foundations at the bottom, fast-moving work at the top.

| Layer | Name | What it tells the model | Example files |
|---|---|---|---|
| 05 (most volatile) | Output files | Stores results, independent of model or tool | `report.md`, `summary.md` |
| 04 | Reusable prompts (skills) | **What** to do. Avoids repetitive prompting. Can run on a schedule. | `extract-actions.md`, `draft-followup.md` |
| 03 | Project context | **Where** to help. What a skilled new hire would need to onboard. | `project-alpha.md` |
| 02 | Personal context | **Who** you are. Modular, pulled in only when relevant. | `profile.md`, `voice.md` |
| 01 (root, read first) | Root file | **How** any model should work with you. Keep it short, point to other layers. | `CLAUDE.md`, `AGENTS.md` |

## Why layers

- Foundations stay still while work moves fast on top.
- The same files travel between models and tools. No lock-in.
- Inheritance: profile → project instructions → prompts and skills. A project can override a global rule on purpose.

## Why markdown

The "programming language" for AI is just structured text.

- Readable by humans and AI.
- One text file, no tool lock-in.
- Versionable, shareable, editable.

```markdown
# Who I am
Jane Doe, programme director at a foundation.

## How I work
- Use bullet points by default
- Give me the blunt truth, no diplomatic softening
- Challenge my assumptions, point out risks even if I don't ask
```

## Keeping it healthy

- **One source of truth.** Keep the files in one folder you control (Drive, local disk). If the model gets you wrong, fix the source file, not the chat. A fix in the chat won't stick.
- **Edit where it's comfortable.** Writing in Google Docs is fine. Export to `.md` and upload that. Same content, two surfaces.
- **Sync cadence:** every two weeks, or right away when a new client or project starts, your voice or positioning changes, or the model keeps getting you wrong. Block 15 minutes.
- **Clean memory.** If the tool has a memory feature, review it regularly and delete what it misremembered.

Templates: [root file](../prompts-and-setup/root-file-template.md), [prompt to build your context files](../prompts-and-setup/build-your-context-prompt.md).
