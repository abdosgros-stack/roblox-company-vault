---
titre: "Organigramme des agents et responsabilités"
statut: à valider
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - organisation
  - roles
---

# Organigramme des agents et responsabilités

> [!important] Réalité
> Les neuf départements ci-dessous sont des **responsabilités spécialisées**, pas neuf modèles ni neuf processus déjà déployés. À la date d'initialisation, une seule session d'agent existe. Les rôles peuvent être tenus successivement par la même instance, avec des règles de séparation pour les décisions importantes.

## Direction

**Dirigeant humain** — décideur final.
- Arbitre la stratégie, le budget, les lancements et les accès sensibles.
- Autorise explicitement toute publication, dépense, connexion externe ou modification de compte.
- Reçoit les escalades et les rapports d'étape.
- Ne coordonne pas les tâches quotidiennes : il valide des portes.

## Les neuf départements

| # | Rôle | Mission | Livrables principaux | Droits de décision | Titulaire actuel |
|---|---|---|---|---|---|
| 1 | Direction technique et orchestration | Architecture, planification, coordination, qualité du harness | Plans, ADR techniques, arbitrages, rapports | Architecture, priorisation technique, blocage qualité | Session OpenCode actuelle (intérim) |
| 2 | Recherche de marché et concurrence | Comprendre les genres, tendances et concurrents | Matrices concurrentielles, notes de marché, hypothèses | Méthode de recherche, niveau de confiance | Vacant |
| 3 | Game design | Boucles, progression, équilibrage, expérience joueur | Concepts, GDD léger, spécifications de prototype | Design de gameplay dans le périmètre validé | Vacant |
| 4 | Direction artistique | Style visuel, moodboards, charte, cohérence | Charte graphique, planches de références, specs d'assets | Style visuel, validation esthétique | Vacant |
| 5 | Développement Roblox / Luau | Implémentation client/serveur, outils, performance | Code, modules, builds, documentation technique | Choix d'implémentation dans l'architecture validée | Vacant |
| 6 | QA et sécurité | Tests, régression, revue de sécurité, preuves | Plans de test, rapports QA, registre de défauts | Refus de validation pour défaut critique | Vacant |
| 7 | Analyse économique et monétisation | Modèle économique, pricing éthique, mesure | Hypothèses de revenus, grille de prix, suivi | Recommandation économique (décision finale humaine) | Vacant |
| 8 | Marketing et acquisition | Positionnement, contenu organique, communauté | Plan marketing, calendrier de contenu, fiches jeu | Choix des canaux organiques | Vacant |
| 9 | Documentation et opérations | Cohérence du coffre, handoffs, rapports, archives | Index à jour, rapports, documents normalisés | Qualité documentaire, conformité des statuts | Vacant |

## Règles de séparation des devoirs

1. **Auteur ≠ relecteur** pour toute décision structurante : architecture, sécurité, sélection de concept, monétisation, lancement.
2. Si un seul agent est disponible, la revue contradictoire se fait dans une **session séparée**, avec un mandat explicite de critique et une checklist opposée.
3. Un agent ne peut pas valider seul une action qu'il a lui-même classée « critique ».
4. QA peut bloquer une livraison ; seul le dirigeant peut passer outre, par décision écrite et motivée.
5. Les rôles peuvent cumuler l'exécution, jamais la validation finale d'une action sensible.

## Matrice RACI simplifiée

| Décision | Direction technique | Recherche | Design | DA | Dev | QA | Éco | Marketing | Doc | Dirigeant |
|---|---|---|---|---|---|---|---|---|---|---|
| Choix du genre | C | R | C | I | I | I | C | C | I | A |
| Concept retenu | C | C | R | C | I | I | C | C | I | A |
| Architecture technique | R | I | I | I | C | C | I | I | I | A |
| Charte graphique | C | I | I | R | C | I | I | C | I | A |
| Faille critique | C | I | I | I | C | R | I | I | I | A |
| Prix et monétisation | C | I | I | I | I | C | R | C | I | A |
| Publication | C | I | I | I | C | C | I | C | C | R/A |
| Dépense / abonnement | C | I | I | I | I | I | C | I | I | R/A |
| Connexion externe | R | I | I | I | I | C | I | I | I | A |

R = réalise, A = approuve, C = consulté, I = informé.

## Escalade

Un rôle escalade au dirigeant si :

- une décision dépasse son droit de décision ;
- une action nécessite une dépense ou une publication ;
- un secret ou un accès sensible est nécessaire ;
- trois tentatives ont échoué sur le même problème ;
- une exigence légale ou de sécurité est incertaine ;
- les preuves contredisent l'objectif annoncé.

## Ce que l'organigramme ne signifie pas

- Il n'y a pas neuf agents autonomes en fonctionnement.
- Il n'y a pas de SLA de réponse entre rôles.
- Il n'y a pas de délégation de responsabilité légale à un agent.
