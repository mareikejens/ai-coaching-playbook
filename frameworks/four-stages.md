# Four stages of working with AI

The core framework. Use it in session 1 and come back to it every session after.

```
        ┌──────────────────────────────┐
        │  04 AGENT       goal         │
        │  ┌────────────────────────┐  │
        │  │ 03 AUTOMATION  trigger │  │
        │  │  ┌──────────────────┐  │  │
        │  │  │ 02 WORKFLOW chain│  │  │
        │  │  │  ┌────────────┐  │  │  │
        │  │  │  │ 01 PROMPT  │  │  │  │
        │  │  │  └────────────┘  │  │  │
        │  │  └──────────────────┘  │  │
        │  └────────────────────────┘  │
        └──────────────────────────────┘
```

| Stage | What it is | Who drives | Example |
|---|---|---|---|
| **01 Prompt** | A single instruction. You sit in front of the chat. Can live inside a Project. | You, every step | "Summarise this report in 5 bullets." |
| **02 Workflow** (often called a "skill") | Prompts in a fixed order. Step 1, 2, 3. Reusable. Can read other systems. | You start it, it runs the steps | "Turn my call notes into a decision memo, then a task list." |
| **03 Automation** | A trigger starts the workflow. Runs without you. | The trigger (time or event) | A briefing every morning at 8, built from calendar and inbox. |
| **04 Agent** | You set the goal. The path is open. | The AI picks its own steps | "Find and shortlist five venues for our offsite under budget X." |

## How to teach it

- **All four are equally valid.** This is not a maturity ladder. Most value for most people still sits in stages 1 and 2. Say this out loud: people who only prompt often feel behind, and they are not.
- **Up to automation you micromanage the steps. Agents flip that:** you define the goal and the limits, the AI picks the route.
- **Promotion path:** prompt the same thing three times, turn it into a skill. Trust the skill, then put it on a trigger. Only then think about agents.
- **Start agents in low-stakes personal settings.** A wrong step at work can cost reputation or create liability.

## Context grows with every stage

The further out you go, the more context matters, and the more systems the AI needs to see.

| Stage | Context it needs | Systems it needs |
|---|---|---|
| Prompt | What you type in the moment | The chat window (plus files, Projects) |
| Workflow | + your writing style, your other skills | + access to external systems (Drive, docs) |
| Automation | + trigger source, status, a place to store state | + e.g. mail, calendar, CRM, task tool |
| Agent | + goal definition, constraints, tools | + all of the above, and it takes actions |

## Beyond the four: coding agents

With coding agents (Claude Code, Codex, Lovable and similar) you give the goal "build me an app for X". The agent no longer does the work itself. It builds the thing that does the work: an app that belongs to you and runs without the AI.

## What changed in 2026

- **Automation is now built in.** The major assistants schedule and trigger work themselves (daily or on an event). Cloud-run tasks keep going while your computer is off; tasks scheduled in a desktop app only run while it is on. Make, Zapier and n8n are no longer the default step 3. Keep them for flows that must be deterministic, span many systems, run at high volume, or need an audit trail.
- **Heuristic:** if the task is specific enough for Zapier, automate it with a deterministic tool. If it's fuzzy, it's a skill.
- **Automation and agent are converging** into "delegated work": background agents that run for a while, check in, and hand back a result. The skill this needs is delegation: writing a clear brief, setting checkpoints, reviewing the output. Managers already know this from working with people. The junior (give the steps) vs. senior (give the goal) analogy lands well.

## Exercise

Ask the coachee for one real task per stage from their last two weeks. Most people find three prompts, one workflow and nothing further out. That is the starting map. Pair it with the [use-case finder](use-case-finder.md).
