# Intake survey

Send this before session 1, so the first session starts with building, not with an interview.

## Three versions, same questions

| Version | Where | Use it when |
|---|---|---|
| Web survey | [survey/index.html](survey/index.html) | You want a branded page with conditional questions. Answers land in a private Google Form and Sheet. Setup steps in [survey/README.md](survey/README.md). |
| Google Sheet | [survey/questions.csv](survey/questions.csv) | You want the question bank in a spreadsheet: import it into Google Sheets (File > Import) and build your own form from it. |
| Plain list | Below | You use any other form tool, or send the questions by email. |

Keep them in step: change a question in `index.html`, `apps-script/Code.gs`, `questions.csv` and this list together.

## Questions

The questions name Claude because that's the tool these coaching series focused on. Swap in the coachee's main tool if it's a different one.

**Tools & Setup**

- **00** Your name
- **01a** Which AI tools are you currently using, even occasionally? Options: Claude · ChatGPT · Microsoft Copilot · Gemini · Perplexity · Other.
- **01b** And the rest of your stack: which of these do you primarily work in day to day? *This tells me where AI can plug in later (connectors, automations).* Options: Google Workspace (Gmail, Drive, Docs) · Microsoft 365 (Outlook, Teams, Word, Excel) · Slack · Notion · Asana · Linear · Trello · Ashby (or another HR/ATS tool) · Other.
- **02** Which Claude surfaces and features have you used? *Check everything you've touched at least once, even briefly.* Options: Claude.ai chat in the browser · Claude desktop app · Claude mobile app · Claude Code · Claude Cowork · Claude in Chrome (browser extension) · Claude for Excel / Microsoft Office · Claude Design · Projects (shared workspaces with knowledge) · Skills (reusable custom workflows) · Connectors / integrations (Gmail, Drive, Calendar...) · None of these beyond basic chat · Other.
- **02a** What have you built or tried with Claude Code? *(Only if 02 includes Claude Code.)*
- **02b** Do you have a GitHub account? Options: Yes · No. *(Only if 02 includes Claude Code.)*
- **03** Do you use any automation platforms? Options: n8n · Make.com · Zapier · IFTTT · Other · None.
- **04** What laptop are you working on? Options: Mac · Windows · Other.

**What's Working, What's Not**

- **05** What's an AI use case you're already using? When did you last use it, and which business problem does it solve for you?
- **06** Show me the real thing. *Paste the actual prompt(s) you used, or even better a share link to the whole chat (in Claude: Share button top-right → copy link) or a copy-paste of the full conversation. Anonymize if needed. Seeing how you actually prompt tells me more than any self-assessment.*
- **07** What have you tried that didn't work? What got in the way? *Same here: paste the prompt or chat if you can.*

**Session One & Looking Ahead**

- **08** How well do you understand how models like Claude actually work under the hood (neural networks, training, why they sometimes make things up)? Options: I have a solid mental model · I know the basics but it's fuzzy · Honestly, it's a black box to me.
- **08a** Would you like the technical fundamentals to be part of our coaching? Options: Yes - dedicated time on this · A little context along the way is enough · Skip the theory - I just want to use the tools. *(Only if 08 is fuzzy or black box.)*
- **09** If you got only ONE thing out of this coaching series, what would it be?
- **10** (homework) Pick the ONE use case you'd most like us to build together in session 1. *Describe it in 2-3 sentences, and have a real (anonymised if needed) example ready: the actual email, doc or spreadsheet.*

**Default offer, if they have no clear goal:** build your personal AI operating system. Personal context as markdown files (tool-agnostic, reusable), one or two real use cases built as skills or automations, and a clear split between work and private AI use.

## Design notes

- Ask for real prompts, not only self-ratings. Self-ratings and actual prompting skill often don't match, in both directions: some of the most advanced setups came from people who called themselves beginners.
- Expect only about half to share a real prompt. Follow up in session 1 by asking them to show you on screen instead.
- Ask how well they understand the models first, and offer the theory question only to people who say it's fuzzy or a black box. Even then, give theory in small doses along the way.
- The most useful answers come from "a use case plus the problem it solves" and "what failed and why".
- Ask live in session 1 what the survey leaves out: their plan, which data must stay out of AI tools, and which tasks come back every week.
- Keep test submissions out of the response sheet, and make the confirmation screen clear enough that people don't submit twice.
- Say "there are no bad answers" and "the messy version is the useful version." People are often embarrassed about how they prompt.
- Number conditional follow-ups with a letter suffix (02a, 08a), so the visible numbering never skips.
