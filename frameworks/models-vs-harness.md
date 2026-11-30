# Models vs. harness

**The model is the core. A handful of labs in the world can afford to build one. Everything else is a harness built around a model.**

A harness is everything around the model:

- the chat window or app itself
- your data and documents it can read
- the tools it can use (connectors, browser, code)
- house rules and memory

ChatGPT, Claude, Copilot, Gemini, Le Chat, your company's internal bot: all harnesses.

## What this means for the coachee

1. **Choose the model on capability and compliance.** Can it do the job, and may your data go there? For most knowledge work, the top models from the leading labs are all good enough. Model choice matters less than it did.
2. **Then build the harness around your work.** Context, skills, connectors, rules. That's where the difference in output quality comes from, and that's what you own.
3. **The asset that travels is your context**, not the tool. Write it in plain markdown so it moves with you (see [context in layers](context-layers.md)).

## Closed vs. open-weight

| | Closed | Open-weight |
|---|---|---|
| What | You rent them via app or API. The weights stay secret. | The model's weights are published. Anyone can download and run them, even fully offline. |
| Who (late 2026) | The leading US labs (OpenAI, Anthropic, Google), and Meta's newest models | Mostly Chinese labs (DeepSeek, Qwen, Kimi, GLM), plus EU-based Mistral and some US releases |
| When | Best capability, managed service | Data must not leave your machine or your provider; cost; full control |

The open-weight front moved: in 2025 Meta's Llama was the reference, by late 2026 most leading open models come from Chinese labs. For EU data residency, Mistral (France) is the usual hosted option, and several providers host open models in the EU.

## Teaching tip

Don't put model names and version numbers on slides. They change every few weeks. Teach the lab landscape and the model-vs-harness distinction, and look up the current flagship models live in the session.

## How the models work, in one slide

Input → black box → output. Language models are neural networks trained on huge amounts of text. They predict likely continuations, so their output is probabilistic: the same question can get different answers, and when they don't know, they can produce a confident, made-up answer. That's why context, explicit instructions and checking the output matter.
