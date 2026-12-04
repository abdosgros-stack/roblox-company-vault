---
titre: "Principes de harness engineering"
statut: actif
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - harness
  - qualite
  - processus
---

# Principes de harness engineering

## Objectif

Faire travailler des agents de façon **prévisible, vérifiable et bornée**, sans dépendre de leur confiance en eux-mêmes.

## Boucle standard

```text
1. PLANIFIER  → objectif, périmètre, critères, risques
2. EXÉCUTER   → petite étape atomique
3. VÉRIFIER   → test, relecture, preuve
4. REVOIR     → regard contradictoire indépendant
5. CONSIGNER  → résultat, preuve, décision, leçon
```

Aucune étape ne peut être sautée pour gagner du temps sur une décision importante.

## Règles

1. **Plan avant exécution** : pas d'action sans objectif et critère d'acceptation.
2. **Petites étapes** : une modification vérifiable à la fois.
3. **Tests avant validation** : un livrable non testé reste `à revoir`.
4. **Revue contradictoire** : le relecteur cherche les défauts, il ne valide pas par politesse.
5. **Boucles limitées** : 3 tentatives maximum, puis escalade.
6. **Régression** : chaque bug corrigé ajoute un test.
7. **Preuves obligatoires** : chemin, commande, sortie, capture, commit.
8. **Limites explicites** : temps, iterations, tokens, périmètre.
9. **Escalade** : blocage, risque, décision hors mandat.
10. **Comparaison mesurable** : pas de « meilleur modèle » sans données.

## Niveaux de rigueur

| Niveau | Exemples | Tests | Revue | Preuve |
|---|---|---|---|---|
| Faible | Note interne, brouillon | Relecture | Non | Fichier |
| Moyen | Document de design, outil | Vérification ciblée | Oui | Fichier + test |
| Élevé | Sécurité, monétisation, publication | Tests complets | Indépendante | Rapport + logs |
| Critique | Compte, secret, paiement | Tests + audit | Double | Preuve signée |

## Revue contradictoire indépendante

- Contexte séparé de l'auteur.
- Mandat : « trouve ce qui est faux, dangereux ou non prouvé ».
- Checklist : faits vs hypothèses, sécurité, périmètre, preuves, régression, éthique.
- Sortie : objections classées (bloquante, majeure, mineure) ou absence d'objection motivée.
- Si un seul agent est disponible, utiliser une session distincte et documenter la limite.

## Limites de ressources

| Ressource | Règle initiale |
|---|---|
| Tentatives par problème | 3 |
| Itérations de design avant revue | 3 |
| Périmètre d'une tâche | 1 objectif vérifiable |
| Temps d'une session | À convenir avec le dirigeant |
| Budget | 0 € |
| Tokens | À mesurer si l'outil l'expose |

## Comparaison mesurable des modèles et compétences

**Protocole (prêt, non exécuté) :**

1. Choisir 5 tâches représentatives : analyse, génération Luau, correction de bug, revue de sécurité, rédaction.
2. Fournir le même contexte et les mêmes contraintes à chaque modèle.
3. Noter avec une grille : exactitude, sécurité, qualité, respect du format, rework nécessaire.
4. Mesurer : temps, tokens si disponible, coût, nombre d'itérations.
5. Faire évaluer à l'aveugle par un relecteur séparé.
6. Consigner les résultats dans le journal d'observabilité.
7. Ne conclure qu'avec un échantillon suffisant et des conditions comparables.

**Interdit :** déclarer un modèle « meilleur » sur une impression ou une seule tâche.

## Anti-patterns

- Confondre sortie fluide et résultat correct.
- Valider sa propre production sensible.
- Empiler les correctifs sans comprendre la cause.
- Ignorer un test qui échoue.
- Changer le critère d'acceptation après l'échec.
- Cacher une limite derrière une formulation vague.

## Application actuelle

Le harness est **documenté**, pas outillé : aucun orchestrateur, aucun journal automatique, aucun benchmark exécuté. Les prochaines étapes sont dans le registre des tâches.
