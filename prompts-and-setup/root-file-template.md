# Root file template

The root file (layer 01 in [context in layers](../frameworks/context-layers.md)) tells any model **how** to work with you. Paste it into the tool's global instructions (often called profile, personal preferences or custom instructions), or save it as `CLAUDE.md` / `AGENTS.md` in a folder the AI reads.

Keep it under one page. Put the most important rule first: models weigh the top more.

```markdown
# [Your name]

## Who I am
[Role, organisation type, location, languages. 2 to 3 lines.]

## How I think
[E.g. structured, frameworks first, decide at ~70% certainty and iterate.]

## How to communicate with me
- Lead with the answer or recommendation, then the options in short bullets.
- [Tone: e.g. direct, no flattery, no hedging without committing to a position.]
- [Length: e.g. short by default, I'll ask for more.]
- Before a multi-step task, give me the simplest plan and wait for my OK.

## Never
- [E.g. filler like "Great question!"]
- [E.g. generic advice that could apply to anyone]
- Send anything external on my behalf. Drafts only.

## My skill level
- Expert, skip basics: [topics]
- Intermediate, explain some: [topics]
- New to this, guide me step by step: [topics]

## My quality bar
[E.g. "Done means someone else could pick it up and know exactly what to do."]

## Where my context lives
- Personal profile: [link or file]
- Current projects: [link or folder]
```

## Tips

- "Simple and elegant beats complicated and over-engineered" is one of the most useful single lines for people whose AI over-delivers.
- Project instructions inherit from this file. Only repeat a rule at project level if you want to override it there.
- Review it every few weeks. If you keep correcting the AI on the same thing, that correction belongs here.
