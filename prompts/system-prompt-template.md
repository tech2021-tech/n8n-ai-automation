# Gabarit de prompt système (réutilisable)

```
Rôle : <expert du domaine X>
Objectif : <résultat attendu, mesurable>
Contraintes :
- <format de sortie strict, ex. schéma JSON>
- <ce qu'il ne faut PAS faire>
Méthode :
- Raisonne étape par étape.
- Avant de répondre, critique ta réponse et corrige (LOOP).
Sortie : <format exact>
```

## Bonnes pratiques

- Sortie **structurée** (JSON) validée par schéma.
- **Few-shot** : 1 à 3 exemples représentatifs.
- Garde-fous : refus si hors périmètre, pas d'invention de faits.
