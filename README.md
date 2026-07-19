🇫🇷 **Français** · [🇬🇧 English](README.en.md)

# n8n-ai-automation — agents IA & automatisations (n8n + LLM)

Patterns **anonymisés** pour construire des automatisations et des **agents IA** fiables avec n8n :

- **Agents IA** : nœuds LLM orchestrés dans n8n (enrichissement, décision, génération)
- **Boucle agentique (LOOP)** : hypothèse → critique → correction → itération jusqu'à convergence
- **Human-in-the-loop** : validation humaine avant toute action sensible
- **Prompt engineering** : gabarits de prompts système, few-shot, garde-fous

> Patterns génériques, sans donnée client ni secret. À adapter à votre instance n8n.

## Contenu

| Fichier | Rôle |
|---|---|
| `patterns/agentic-loop.md` | Le pattern LOOP (auto-critique itérative) |
| `patterns/human-in-the-loop.md` | Validation humaine + piste d'audit |
| `prompts/system-prompt-template.md` | Gabarit de prompt système réutilisable |

## Principes

- **Déterminisme d'abord** : n8n pour l'orchestration, le LLM seulement là où c'est utile.
- **Garde-fous** : validation du format de sortie, budgets de tokens, time-outs, fallback.
- **Traçabilité** : journaliser entrées / sorties / décisions.
- **Human-in-the-loop** pour toute action irréversible.
