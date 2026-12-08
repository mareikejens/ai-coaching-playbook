# Context in layers

**Core principle: context is everything.** The model is the same for everyone. What makes the output yours is the context you give it. Put each piece of context in the layer where it belongs, so the model gets what matters and you never re-explain yourself.

## Where context lives

From always true to right now. Each layer inherits from the one above it: profile → project → skill.

| Layer | What lives here | Example | Changes |
|---|---|---|---|
| **Profile** | Who you are, and how it should work with you | "Programme director at a foundation. Be direct, say when you don't know." | Rarely |
| **Project** | Standing rules for one area of work | "Grant reviews: what good looks like, who reads it." | When the area changes |
| **Prompt & skill** | The task at hand. Repeat it, and it becomes a skill. | "Rank this batch of applications" → `rfp-first-pass` | Every chat |
| **Linked docs** | Reference that others edit too | Team structure, AI policy, the backlog | Linked, not pasted |
| **Connectors** | Live data | My open tasks, this week's calendar | Fresh each run |

**Rule of thumb:** put each piece at the highest layer where it's always true. Link living docs, don't copy them in.

### Sorting a project that "doesn't do much"

A project holds context. It needs a job. Sort what's in it:

- **Context** (role, audience, the team, 3 to 5 of your best past examples): keep in the project.
- **Procedure** (the steps you repeat): move to skills, one per recurring task.
- **Preferences** (language, tone, format): move to your profile.
- **Hard rules** ("never write to the task tool"): keep them where they are, and in the skill too.

Then give the project one recurring ask. That's what you come back for.

## Your files underneath

The layers above live in your tool. Keep the source in plain markdown (`.md`) files you own, so they travel between tools.

| File | What it tells the model | Example files |
|---|---|---|
| Root file | **How** any model should work with you. Keep it short, point to the others. | `CLAUDE.md`, `AGENTS.md` |
| Personal context | **Who** you are. Modular, pulled in only when relevant. | `profile.md`, `voice.md` |
| Project context | **Where** to help. What a skilled new hire would need to onboard. | `project-alpha.md` |
| Skills | **What** to do. Avoids repetitive prompting. Can run on a schedule. | `extract-actions/SKILL.md` |
| Outputs | Results, independent of model or tool | `report.md`, `summary.md` |

## Why markdown

The "programming language" for AI is just structured text.

- Readable by humans and AI.
- One text file, no tool lock-in.
- Versionable, shareable, editable.
- A fix in the file sticks. A fix in the chat doesn't.

```markdown
# Who I am
Jane Doe, programme director at a foundation.

## How I work
- Use bullet points by default
- Give me the blunt truth, no diplomatic softening
- Challenge my assumptions, point out risks even if I don't ask
```

## Keeping it healthy

- **One source of truth.** Keep the files in one folder you control (Drive, local disk). If the model gets you wrong, fix the source file, not the chat.
- **Edit where it's comfortable.** Writing in Google Docs is fine. Export to `.md` and upload that. Same content, two surfaces.
- **Sync cadence:** every two weeks, or right away when a new client or project starts, your voice or positioning changes, or the model keeps getting you wrong. Block 15 minutes.
- **Clean memory.** If the tool has a memory feature, review it regularly and delete what it misremembered.
