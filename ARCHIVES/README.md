---
titre: "Archives — règles"
statut: actif
proprietaire: "Documentation et opérations"
derniere_maj: 2026-12-03
tags:
  - archives
---

# Archives

## Règle

**On ne supprime pas.** Un document obsolète, remplacé ou abandonné est déplacé ici avec une note de contexte.

## Nommage

```text
AAAA-MM-JJ_SUJET_RAISON.md
```

Exemple : `2026-12-03_ANCIENNE_STRATEGIE_REMPLACEE.md`.

## En-tête obligatoire

```yaml
---
titre: "..."
statut: archivé
archive_le: AAAA-MM-JJ
remplace_par: "chemin/ou/ADR"
raison: "..."
---
```

## Traçabilité

- Ajouter une ligne dans l'index des archives.
- Mettre à jour les liens qui pointaient vers le document.
- Ne jamais réutiliser le nom d'un document archivé pour un nouveau contenu.

## Index des archives

| Date | Document | Raison | Remplacé par |
|---|---|---|---|
| — | — | — | — |
