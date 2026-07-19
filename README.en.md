[🇫🇷 Français](README.md) · 🇬🇧 **English**

# n8n-ai-automation — AI agents & automations (n8n + LLM)

**Anonymized** patterns to build reliable automations and **AI agents** with n8n:

- **AI agents**: LLM nodes orchestrated in n8n (enrichment, decision, generation)
- **Agentic loop (LOOP)**: hypothesis → critique → fix → iterate until convergence
- **Human-in-the-loop**: human validation before any sensitive action
- **Prompt engineering**: system-prompt templates, few-shot, guardrails

> Generic patterns, no client data or secrets. Adapt to your own n8n instance.

## Contents

| File | Role |
|---|---|
| `patterns/agentic-loop.md` | The LOOP pattern (iterative self-critique) |
| `patterns/human-in-the-loop.md` | Human validation + audit trail |
| `prompts/system-prompt-template.md` | Reusable system-prompt template |

## Principles

- **Determinism first**: n8n for orchestration, the LLM only where it adds value.
- **Guardrails**: output-format validation, token budgets, time-outs, fallback.
- **Traceability**: log inputs / outputs / decisions.
- **Human-in-the-loop** for any irreversible action.
