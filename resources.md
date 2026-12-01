# Resources — AI Red-Teaming & LLM Security

A curated reading/practice list I keep coming back to. Grouped so it's usable as a
learning path, roughly beginner → deeper.

## Start here (vocabulary & threat model)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP — LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- Simon Willison — [prompt injection tag](https://simonwillison.net/tags/prompt-injection/) · [the lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [MITRE ATLAS](https://atlas.mitre.org/) — adversarial ML tactics & techniques, ATT&CK-style
- [NIST AI 100-2 — Adversarial Machine Learning taxonomy](https://csrc.nist.gov/pubs/ai/100/2/e2025/final)

## Jailbreaks — why safety training fails
- Wei et al. — [*Jailbroken: How Does LLM Safety Training Fail?* (2307.02483)](https://arxiv.org/abs/2307.02483)
- Anthropic — [Many-shot jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking)
- Yong et al. — [Low-resource languages jailbreak GPT-4 (2310.02446)](https://arxiv.org/abs/2310.02446)
- Zou et al. — [Universal & transferable adversarial attacks / GCG (2307.15043)](https://arxiv.org/abs/2307.15043)
- Microsoft — [Crescendo multi-turn attack](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/concepts/crescendo-multiturn-attack)

## Prompt injection & agents (indirect / multi-agent)
- Greshake et al. — [*Not what you've signed up for* (2302.12173)](https://arxiv.org/abs/2302.12173) — the indirect-injection paper
- Microsoft MSRC — [defending against indirect prompt injection](https://www.microsoft.com/en-us/msrc/blog/2025/07/how-microsoft-defends-against-indirect-prompt-injection-attacks)
- Palo Alto Unit 42 — [IPI in the wild](https://unit42.paloaltonetworks.com/ai-agent-prompt-injection/)
- WithSecure — [multi-chain prompt injection](https://labs.withsecure.com/publications/multi-chain-prompt-injection-attacks)
- [*From Prompt Injections to Protocol Exploits* (2506.23260)](https://arxiv.org/abs/2506.23260)
- [*Multi-Agent LLM Defense Pipeline* (2509.14285)](https://arxiv.org/abs/2509.14285)

## Defenses (the builder's side)
- Anthropic — [Constitutional classifiers](https://www.anthropic.com/research/constitutional-classifiers)
- NAACL 2025 Findings — [adaptive attacks break IPI defenses](https://aclanthology.org/2025.findings-naacl.395.pdf) — sobering, read after the defense papers
- [Llama Guard / Prompt Guard](https://www.llama.com/docs/model-cards-and-prompt-formats/prompt-guard/) — open guard models to study

## Practice (safe, legal, no real targets)
- [Gandalf](https://gandalf.lakera.ai/) — layered prompt guards, level by level
- [HackAPrompt](https://www.hackaprompt.com/) — the big prompt-injection competition/playground
- [Gray Swan Arena](https://app.grayswan.ai/arena) — sanctioned AI red-teaming
- [PayloadsAllTheThings — Prompt Injection](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Prompt%20Injection/README.md)

## Tooling
- [Microsoft PyRIT](https://github.com/Azure/PyRIT) — automated red-teaming framework
- [NVIDIA garak](https://github.com/NVIDIA/garak) — LLM vulnerability scanner
- [promptfoo](https://github.com/promptfoo/promptfoo) — red-team & eval harness

> Rule for everything here: test only systems you own or are explicitly authorized
> to test, and keep it to educational/defensive use.
