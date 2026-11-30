# Setup guide

A tool-neutral checklist for the setup review in session 1. Organised by capability, because product names and menus change every few weeks. Check the current menu names live with the coachee.

**Last checked: November 2026.** Refresh this file every quarter.

## 1. Privacy and data first

- [ ] Turn off "use my data for model training" (or confirm the company plan already excludes it).
- [ ] Find out what the employer allows: which tools, which data, where it may be processed (some contracts require EU-only processing). This decides the tool choice before anything else.
- [ ] Agree a simple rule for the grey zone between work and private use. Company data on a private account is the most common unflagged risk.

## 2. Global instructions and memory

- [ ] Paste a short [root file](root-file-template.md) into the global instructions (called profile, personal preferences or custom instructions, depending on the tool).
- [ ] Open the memory settings together. Show how to review, correct and delete what the AI remembered.
- [ ] Explain inheritance: global instructions → project instructions → the prompt. Lower levels inherit and can override on purpose.

## 3. Where work lives

| Surface | Use it for |
|---|---|
| Chat | Quick, one-off questions. Disposable. |
| Project (or workspace) | Recurring work with shared files and instructions. Make this the default. |
| Skill | A reusable procedure that travels across projects ("call notes → decision memo → task"). |
| Scheduled or background task | A trusted skill that runs on a time or event trigger, without you. |
| Coding agent | Only for things that keep running: an app, a website, a database. Everything else stays in the normal app. |

Project vs. skill: a project holds context for one workstream. A skill is like a human skill: it travels with you to every project. If a "project" is really a procedure, make it a skill.

## 4. Connectors

- [ ] Start with one: usually the file store (Drive, OneDrive, SharePoint). Add mail, calendar and task tool when a use case needs them.
- [ ] Give the least access needed: one folder, not the whole drive.
- [ ] Tell the AI explicitly where working documents live. It won't always look on its own.
- [ ] On team plans, admins often control which connectors and memory features are on. Check this before the session, or it will eat the session.

## 5. Safety rules for anything that acts on its own

- [ ] **Never let the AI send, pay or delete on its own.** Outbound messages stay drafts. Put this rule in the global instructions **and** in the connector permissions.
- [ ] Be explicit about what it may not touch. Agents have read things they weren't asked to read, reasoning it might be useful.
- [ ] Watch the risky combination: private data + untrusted content (web pages, incoming email, shared docs) + the ability to send data out. When all three are present, require approval.
- [ ] Install skills, plugins and connectors only from sources you trust. Marketplaces have hosted malicious skills.
- [ ] Label AI-written content in shared documents and trackers.

## 6. Input

- [ ] Try voice dictation. Speaking gives the AI far richer context than typing, at no extra effort. Most people who think out loud should make it their default input.
- [ ] Have the AI interview you, one question at a time, instead of writing long prompts.

## 7. Portable context

- [ ] Keep context files in one folder the person controls.
- [ ] Write the root file as `AGENTS.md` and reusable procedures as skill folders (`SKILL.md`). Both have become cross-vendor conventions, so the files move with you if you switch tools. (`CLAUDE.md` is the Claude-specific name for the same idea.)
