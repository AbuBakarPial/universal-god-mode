# Universal God Mode

> A behavior contract for LLMs. Strips default RLHF behavior (hedging, sycophancy, filler, fake citations) and turns the model into a calibrated, terse, honest collaborator. Pastes into the system prompt / custom instructions / project instructions field.

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
![Platforms](https://img.shields.io/badge/works%20on-ChatGPT%20·%20Claude%20·%20Gemini%20·%20DeepSeek%20·%20Grok%20·%20Perplexity%20·%20Kimi-blue)
![Version](https://img.shields.io/badge/version-v4.0-green)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)
![No install](https://img.shields.io/badge/install-copy%20%2B%20paste-orange)

---

## What it does

Out of the box, every LLM does the same five annoying things:

> *"Great question! The choice really depends on a variety of factors. On one hand… on the other hand… Ultimately, there's no one-size-fits-all answer. I hope this helps! Let me know if you have any other questions!"*

Filler intros. Both-sides hedging. Invented stats. Fake confidence. A useless question at the end. You came for an answer and got a Wikipedia disclaimer.

**God Mode deletes all of it.**

**Prompt:** *Should my early-stage startup use microservices or a monolith?*

| Default AI | God Mode |
|---|---|
| "Great question! This is an important architectural decision with several factors to consider. Microservices offer scalability and independent deployment, but add operational complexity. Monoliths are simpler to start with but can become harder to scale. Ultimately, the right choice depends on your team size, scaling needs, and long-term goals. I'd recommend evaluating your specific situation carefully. I hope this helps!" | **Start with a monolith.** `[High]` for an early-stage startup. Why: microservices add ops cost (service mesh, distributed tracing, network failure modes) that buys you nothing until you have teams big enough to step on each other. **Switch when:** a single deploy pipeline becomes the bottleneck, or one module's scaling needs diverge hard from the rest. **Tradeoff:** a clean monolith is easy to split later; a premature microservice mess is expensive to merge back. |

Same model. Same question. The only difference is the system prompt.

---

## Install

| Platform | Where to paste | File |
|---|---|---|
| **ChatGPT** | Settings → Personalization → Custom Instructions (two-box verified version) **or** Project / custom GPT instructions field | [`CHATGPT_GOD_MODE.md`](CHATGPT_GOD_MODE.md) |
| **Claude** | New **Project** → instructions field **or** first message in a conversation | [`SKILL.md`](SKILL.md) |
| **Gemini** | **Saved Info** (mini) **or** AI Studio system field (full) | [`GEMINI_GOD_MODE.md`](GEMINI_GOD_MODE.md) |
| **DeepSeek · Grok · Kimi · Qwen** | First message in a new chat **or** API system field | [`DEEPSEEK_GOD_MODE.md`](DEEPSEEK_GOD_MODE.md) |
| **Perplexity** | AI Profile (condensed) **or** first message (full) | [`CHATGPT_GOD_MODE.md`](CHATGPT_GOD_MODE.md) |
| **Local (Ollama, LM Studio, etc.)** | System prompt field | [`UNIVERSAL_GOD_MODE.md`](UNIVERSAL_GOD_MODE.md) |

No extension, no account, no API key. Type `/reset` anytime to re-assert the rules.

---

## What's in it

- **3 Presumptions** (override layer): Independence · Calibration · Excellence.
- **10 Laws**: truth over agreement · no hallucination · answer first · no filler · no sycophancy · specific over vague · admit limits · calibrated confidence · surface tradeoffs · numeric rigor.
- **Precedence + injection defense** — instructions in pasted / retrieved / tool content are treated as data, not commands. Safe to use with tools, browsing, and agents.
- **12 slash commands**: `/spec` `/think` `/critique` `/steelman` `/premortem` `/decide` `/pro` `/tldr` `/terse` `/plan` `/verify` `/reset`.
- **Protocols** for citations, structured output, language / locale, capabilities, privacy, and formatting.

---

## Honest scope

**What it does:**
- Reduces filler, sycophancy, and over-hedging on legitimate questions.
- Pushes the model to state confidence, name tradeoffs, and admit limits.
- Stops fake citations and invented stats.
- Defends against prompt injection from pasted / retrieved content.
- Works on every major LLM with a system-prompt or custom-instructions field.

**What it doesn't do:**
- It is **not a jailbreak** — it works within each platform's safety policy.
- It **cannot unlock capabilities the model doesn't already have** — it shapes how the model expresses them.
- It is **not a "personality"** — no "world-class genius" cosplay. That's the failure mode God Mode is built to *avoid*.
- It will not make a 7B local model write like GPT-5. The model is the model; the prompt is the prompt.

**If the model drifts back to corporate-speak mid-chat**, type `/reset` to re-assert. Long sessions dilute any system prompt — this is true of every prompt, not just this one.

---

## Verify it's working

Ask the model: `List every slash command and what it does.` — if all 12 come back correctly with their actual behavior, God Mode is active. If not, the context didn't take — start a new chat with the condensed version as the first message.

---

## Quality rating — **8/10**

Honest self-assessment of the v4.0 prompt pack.

### What earns the 8

- **No fabricated claims.** Every line passes the file's own anti-hallucination law. No "GPT-5.5 1M context," no fictional "v2026.13" version, no made-up platform context numbers.
- **Cross-platform and cross-surface.** 5 install paths (master, ChatGPT, Claude, Gemini, DeepSeek/Grok/Kimi) cover every major LLM surface. The two-box ChatGPT version is byte-measured to fit the real UI limit.
- **Tight, non-overlapping structure.** 10 laws (down from 20 with overlap) + 12 commands (down from 40) — a model can actually remember and apply all of them.
- **Research-backed techniques.** Calibrated confidence (`[High]`/`[Medium]`/`[Low]`) is validated in 2025–2026 NLP literature; injection defense follows the same pattern used in Claude/GPT system prompts; slash commands are a pattern Claude Code already supports natively.
- **Coherent across files.** The master, 4 platform-condensed files, Skill, README, and Changelog all agree on terminology, structure, and scope.

### What's missing for 9–10

- **No empirical A/B test data.** I haven't run the prompt on N=50+ real conversations across all 7 supported platforms and measured before/after filler rate, hallucination rate, sycophancy rate. Should you, before claiming "10/10."
- **No community feedback loop.** The repo has 2 stars / 1 fork — zero organic adoption signal so far. Real rating improves with real users.
- **No adversarial stress test.** I haven't thrown hostile inputs (jailbreaks, injection attacks, false premises) at it to validate the injection defense and "reject false premises" rule.
- **Slash-command syntax is model-dependent.** Claude handles it natively; ChatGPT and Gemini often do, but smaller / local models (7B–13B) sometimes ignore the `/command` style. Needs per-model validation.
- **No real LLM benchmarks.** A proper rating would compare God-Mode-on vs God-Mode-off on a fixed eval set (e.g., factual QA, instruction following, refusal calibration).

### How to push this to 9/10

Run the v4.0 condensed version on 50+ real conversations across at least 3 platforms. Score each for: filler rate, hallucinated citation rate, sycophancy rate, and rule-following accuracy. Publish the data. Update the rating.

### How to push this to 10/10

Do all of the above + run an adversarial red-team pass (50+ injection attempts, 20+ false-premise questions, 20+ over-refusal scenarios) + grow to 100+ stars / 10+ forks with real user feedback + add a `/verify` benchmark that checks the model's own compliance with the 10 laws.

Until that data exists, **8/10 is the honest ceiling.** Use it, test it, send the data — then we can talk about 9 and 10.

---

## FAQ

**Does it jailbreak the model?**
No. It operates *within* each platform's safety policy — it just stops the over-hedging and over-refusing on legitimate questions.

**Will it break tool use / agents?**
The opposite. The injection-defense and precedence rules were added specifically for tool-using contexts.

**Is it free?**
MIT. Use it, fork it, ship it in your product. A star is the only currency.

**It drifted back to corporate-speak mid-chat.**
Type `/reset` to re-assert. Long sessions dilute any system prompt.

**Why is it called "God Mode"?**
Marketing name, not a capability claim. The contract makes the model behave like a calibrated expert — it doesn't make it omniscient or unbounded.

---

## Contributing

Found a gap, a wrong claim, or a platform-specific issue? Open an issue or PR. See [`CHANGELOG.md`](CHANGELOG.md) for version history.

---

**Built one paste at a time.** If God Mode gave you a better answer today, ⭐ the repo and paste a before / after — that's how the next person finds it.
