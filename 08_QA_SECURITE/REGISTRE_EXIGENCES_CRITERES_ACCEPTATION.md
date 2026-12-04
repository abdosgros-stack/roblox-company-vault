---
titre: "Registre des exigences et critères d'acceptation"
statut: actif
proprietaire: "QA et sécurité"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - exigences
  - acceptation
  - qualite
---

# Registre des exigences et critères d'acceptation

> [!note] Statuts
> `satisfait` = preuve existante ; `partiel` = documenté mais non appliqué ; `à vérifier` = dépend d'une action future ; `non satisfait` = écart.

## Exigences de gouvernance

| ID | Exigence | Priorité | Critère d'acceptation | Vérification | Statut |
|---|---|---|---|---|---|
| REQ-001 | Budget 0 € | Critique | Aucun abonnement, API payante, essai avec carte ou achat | Revue du registre des outils + relevés | Satisfait (documenté) |
| REQ-002 | Aucune publication/dépense/compte sans accord | Critique | Accord écrit, daté, limité | Journal des décisions | Satisfait (règle) |
| REQ-003 | Aucun secret exposé | Critique | Aucun secret dans le coffre, logs, rapports | Recherche de motifs, revue | Satisfait (aucun secret collecté) |
| REQ-004 | Faits / hypothèses / opinions distingués | Haute | Chaque affirmation importante est étiquetée | Relecture par échantillon | Satisfait (convention) |
| REQ-005 | Preuve avant clôture | Critique | Chaque tâche terminée référence une preuve | Registre des tâches | Satisfait (règle) |
| REQ-006 | Pas d'action inventée | Critique | Aucune affirmation non exécutée | Revue croisée | Satisfait (règle) |
| REQ-007 | Escalade en cas de blocage | Haute | Format d'escalade défini | Règles de communication | Satisfait |

## Exigences documentaires

| ID | Exigence | Critère d'acceptation | Vérification | Statut |
|---|---|---|---|---|
| REQ-008 | 16 dossiers créés | Tous présents dans le coffre | `Test-Path` | Satisfait |
| REQ-009 | Documents fondateurs présents | 16 contenus demandés | Inventaire | Satisfait |
| REQ-010 | Aucun fichier écrasé | Notes existantes intactes | Comparaison avant/après | Satisfait |
| REQ-011 | Index navigable | Liens et carte des dossiers | Lecture | Satisfait |
| REQ-012 | Modèles réutilisables | Handoff, tâche, décision, rapport | Présence dans `TEMPLATES` | Satisfait |

## Exigences d'organisation

| ID | Exigence | Critère d'acceptation | Vérification | Statut |
|---|---|---|---|---|
| REQ-013 | 9 rôles définis | Missions et responsabilités | Organigramme | Satisfait |
| REQ-014 | Séparation auteur/relecteur | Règle écrite et applicable | Règles de communication | Satisfait (règle) |
| REQ-015 | Mémoire partagée | Source de vérité unique + handoff | Document mémoire | Satisfait (architecture) |
| REQ-016 | Modifications concurrentes limitées | Protocole de verrouillage conventionnel | Document mémoire | Partiel (pas de verrou technique) |

## Exigences de sécurité

| ID | Exigence | Critère d'acceptation | Vérification | Statut |
|---|---|---|---|---|
| REQ-017 | Moindre privilège | Matrice de permissions | Politique de sécurité | Satisfait (règle) |
| REQ-018 | Autorisation pour actions sensibles | Liste explicite + preuve | Politique + journal | Satisfait (règle) |
| REQ-019 | Sécurité des comptes Roblox | 2FA, pas de cookie partagé | Audit humain | À vérifier |
| REQ-020 | Données joueurs minimisées | Politique de collecte | Revue de code future | À vérifier |

## Exigences de production

| ID | Exigence | Critère d'acceptation | Vérification | Statut |
|---|---|---|---|---|
| REQ-021 | Chaîne Luau gratuite | Outils installés et testés | Registre des outils | À faire |
| REQ-022 | Tests avant validation | Tests unitaires + intégration | CI / rapports | À faire |
| REQ-023 | Revue contradictoire | Revue indépendante des décisions | Journal des décisions | Partiel (règle) |
| REQ-024 | Boucles limitées | 3 tentatives puis escalade | Règles | Satisfait (règle) |
| REQ-025 | Tests de régression | Un test par bug corrigé | Suite de tests | À faire |
| REQ-026 | Comparaison mesurable des modèles | Protocole + métriques | Harness | À faire |

## Exigences de contenu

| ID | Exigence | Critère d'acceptation | Vérification | Statut |
|---|---|---|---|---|
| REQ-027 | Recherche concurrentielle méthodique | Sources datées, matrice | Livrable de recherche | À faire |
| REQ-028 | DA avant production | Moodboard + charte validés | Dossier DA | À faire |
| REQ-029 | Sélection argumentée | Grille pondérée appliquée | Fiche de score | À faire |
| REQ-030 | Monétisation éthique | Pas de pay-to-win, pas de manipulation | Revue + politique | Satisfait (règle) |

## Exigences d'observabilité

| ID | Exigence | Critère d'acceptation | Vérification | Statut |
|---|---|---|---|---|
| REQ-031 | Journal des tâches/outils/erreurs | Entrées datées | Journal | Satisfait (initialisé) |
| REQ-032 | Coûts et quotas suivis | Coût 0 € vérifié, quotas notés | Journal | Partiel (coût non facturé vérifiable) |
| REQ-033 | Décisions traçables | ADR numérotées | Journal des décisions | Satisfait |

## Règle d'acceptation

Une exigence ne passe à `satisfait` que si la preuve est **accessible et reproductible**. Une déclaration d'intention reste `partiel`.
