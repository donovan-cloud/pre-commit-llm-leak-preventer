# Local Pre-Commit Hook LLM Credential Leak Preventer

[![Framework](https://img.shields.io/badge/Framework-Pre--Commit-citrine.svg)](https://pre-commit.com/)
[![Security Engine](https://img.shields.io/badge/Security-Secret%20Detection-red.svg)](https://github.com/gitleaks/gitleaks)
[![Target](https://img.shields.io/badge/Target-GenAI%20%2F%20LLM%20Tokens-blueviolet.svg)](https://openai.com/)

## Operational Overview

This repository contains a specialized, local security engineering framework designed to shield corporate Git history from high-cost API key exposure. 

As developers rapidly build AI applications, they frequently accidently hardcode API keys for model vendors into source control. This solution implements a client-side **Pre-Commit Hook configuration** combined with targeted **Gitleaks regex signatures**. If a developer attempts to type `git commit`, the hook instantly intercepts the request, runs a localized multi-pattern scan across all staged file blocks, and aggressively blocks the commit if OpenAI, Anthropic, HuggingFace, or AWS secret access keys are discovered in plain text.

---

### Core Security Controls Enforced

* **Zero-Trust Client-Side Guardrail:** Stops exposed AI vendor authentication tokens from ever leaving a developer's workstation machine.
* **Targeted GenAI Signature Mapping:** Outlines high-fidelity regex matches explicitly tuned for active modern LLM service tokens.
* **Zero Terminal Friction Implementation:** Plugs natively into standard enterprise Git hooks without breaking regular dev workflows.

---

## 📂 Repository Structural Mapping

```text
pre-commit-llm-leak-preventer/
├── README.md                      # System architecture overview
├── .pre-commit-config.yaml        # Main pre-commit pipeline manifest configuration
└── .gitleaks.toml                 # Custom regular expression signature ledger
