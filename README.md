<h1 align="center">🧪 AI Red-Team Notes</h1>

<p align="center">
  Educational, defense-oriented notes on <b>LLM & AI-agent security</b> —
  how prompt-based attacks work, and how to build systems that resist them.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/topic-AI%20security-7c3aed?style=flat-square" />
  <img src="https://img.shields.io/badge/focus-prompt%20injection-1e3a8a?style=flat-square" />
  <img src="https://img.shields.io/badge/stance-defensive%20%2F%20educational-16a34a?style=flat-square" />
</p>

---

## 📖 About

These are my working notes from studying and red-teaming large language models
and **multi-agent AI systems**. The goal is to explain the *mechanisms* behind
prompt-based attacks clearly enough that you can **recognize and defend against
them** — the way a good web-security writeup teaches you both the bug and the fix.

## 📝 Writeups

| Writeup | What it covers |
|---|---|
| [**Multi-Agent Prompt Injection**](writeups/multi-agent-prompt-injection.md) | How injection changes once you have an orchestrator + sub-agents + tools: the input/output classifier topology, orchestrator-laundered requests, lateral & indirect injection, and a full defender's checklist |
| [**Jailbreak Techniques & Defenses**](writeups/jailbreak-techniques-and-defenses.md) | A conceptual tour of prompt-attack families — hierarchy, intent-disguise, surface-form and context attacks — each with why models fall for it and how to defend. Harmless examples only |

Plus a curated [**resources & reading list**](resources.md) — papers, defenses,
tooling, and safe places to practice.

*More on the way — notes on evaluating agent robustness.*

## 🧭 Guiding idea

> An LLM can't reliably tell its own instructions apart from text it's only
> supposed to be processing. Almost every attack in here is a variation on that
> one fact — and almost every defense is a way of **not trusting text based on
> where it appears.**

## ⚠️ Disclaimer

For education and defense only. Test only systems you own or are explicitly
authorized to test. Nothing here is intended to help bypass safety measures or
produce harmful content.

## 📚 Core references

- [OWASP — LLM Prompt Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Simon Willison — The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [Microsoft MSRC — Defending against indirect prompt injection](https://www.microsoft.com/en-us/msrc/blog/2025/07/how-microsoft-defends-against-indirect-prompt-injection-attacks)
- [Novel Universal Bypass for All Major LLMs](https://www.hiddenlayer.com/research/novel-universal-bypass-for-all-major-llms)
