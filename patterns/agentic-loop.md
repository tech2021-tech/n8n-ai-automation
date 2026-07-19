# Pattern « LOOP » — auto-critique itérative

Un agent qui **s'auto-corrige** avant de répondre :

1. **Hypothèse** — proposer une première réponse / solution.
2. **Critique** — lister explicitement failles, cas limites, hypothèses non vérifiées.
3. **Correction** — réviser en tenant compte de la critique.
4. **Itération** — répéter (2)-(3) jusqu'à **convergence** (plus d'amélioration matérielle) ou budget atteint.

## Pourquoi

- Réduit erreurs et hallucinations sur les tâches de raisonnement.
- Rend le raisonnement **auditable** (chaque itération est tracée).

## Implémentation n8n (schéma)

```
LLM "proposer" -> LLM "critiquer" -> LLM "réviser" -> condition de sortie (convergence / N max)
```

Garde-fous : compteur d'itérations, budget de tokens, validation du format de sortie.
