---
titre: "Plan d'initialisation de l'entreprise"
statut: actif
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - plan
  - initialisation
---

# Plan d'initialisation

> [!note] Principe
> Ce plan organise la montée en capacité **sans dépense et sans connexion externe**. Chaque phase a une porte de sortie vérifiable. Une phase non validée bloque la suivante, sauf dérogation humaine écrite dans le journal des décisions.

## Vue d'ensemble

| Phase | Objectif | Livrables | Porte de sortie | État |
|---|---|---|---|---|
| 0 | Vérifier le terrain | Chemins, coffre, outils présents | Preuves consignées | **Terminé** |
| 1 | Poser la mémoire | 16 dossiers, documents fondateurs, modèles | Index + état réel + handoff | **Terminé** |
| 2 | Revue humaine | Lecture des documents, corrections | Validation écrite du dirigeant | **En attente** |
| 3 | Outillage gratuit | Chaîne Luau, Git, CI locale | Installation autorisée et testée | À faire |
| 4 | Recherche et design | Étude marché, 3 concepts, DA | Dossier de sélection argumenté | À faire |
| 5 | Prototype | Boucle jouable minimale | Test interne reproductible | À faire |
| 6 | QA et durcissement | Tests, sécurité, performance | Rapport QA sans bloquant critique | À faire |
| 7 | Préparation lancement | Fiche jeu, assets, plan marketing | Autorisation humaine explicite | À faire |

## Phase 0 — Vérification du terrain (terminée)

**Faits établis :**

- Coffre réel : `C:\Users\scorp\OneDrive\Documents\Obsidian Vault`.
- Le chemin `C:\Users\scorp\OneDrive\Documents` est le parent, pas le coffre.
- Studio Roblox installé ; chaîne Luau absente ; Git, Node, Python présents.
- Aucun agent spécialisé, MCP ou automatisation vérifié.

**Preuves :** voir [[01_ETAT_INFRASTRUCTURE|État réel de l'infrastructure]] et [[JOURNAL_OBSERVABILITE|Journal d'observabilité]].

## Phase 1 — Mémoire documentaire (terminée)

Création des 16 dossiers et des documents fondateurs listés dans l'index. Aucun fichier existant n'a été écrasé. Les 4 notes présentes avant l'opération sont intactes.

## Phase 2 — Revue humaine (en attente)

**Objectif :** le dirigeant valide les règles, les rôles, les critères et les limites.

**Points à arbitrer :**

1. Nom de travail de l'entreprise et périmètre (un jeu ou un portefeuille).
2. Acceptation des portes d'approbation (publication, dépense, comptes, connexions).
3. Autorisation ou non d'installer la chaîne Luau gratuite.
4. Niveau d'autonomie accordé aux agents sur les fichiers et les tests.
5. Fréquence des rapports et format d'escalade.

**Sortie :** décisions consignées dans [[JOURNAL_DECISIONS|le journal des décisions]], statut des documents mis à jour.

## Phase 3 — Outillage gratuit (à faire, autorisation requise)

**Candidats :** Git (déjà présent), Rojo, Wally, StyLua, Selene, Luau CLI/Lune, TestEZ ou Jest-Lua, GitHub Actions gratuit.

**Contraintes :**

- Aucun outil payant, aucun essai avec carte bancaire.
- Vérifier licence, source et compatibilité avant installation.
- Tester chaque outil sur un projet jouet avant de l'inscrire « validé ».
- Ne pas installer pendant la phase documentaire actuelle.

**Sortie :** registre des outils à jour avec preuves de version et test.

## Phase 4 — Recherche et design (à faire)

1. Étudier 2 à 3 genres Roblox avec des sources publiques.
2. Produire une matrice concurrentielle factuelle et des hypothèses explicites.
3. Rédiger 3 concepts d'une page.
4. Appliquer la grille de sélection et tuer les concepts faibles.
5. Produire un moodboard et une charte graphique provisoire.

**Sortie :** un concept retenu, avec risques et critères d'abandon.

## Phase 5 — Prototype (à faire)

**Périmètre :** une boucle de jeu de 3 à 5 minutes, un serveur, un client, une sauvegarde minimale si nécessaire.

**Limites :** 2 semaines de travail effectif (hypothèse), 3 itérations maximum avant escalade, aucun asset payant.

**Sortie :** build de test, instructions de lancement, journal de playtest.

## Phase 6 — QA et durcissement (à faire)

Tests fonctionnels, régression, sécurité des remotes, robustesse réseau, performance mobile, accessibilité de base. Aucun lancement si un défaut critique ou une faille exploitable reste ouvert.

## Phase 7 — Préparation du lancement (à faire)

Fiche Roblox, icône, vignettes, description, politique de monétisation, plan de contenu organique. **Aucune publication sans autorisation humaine explicite et écrite.**

## Boucles et escalade

- 3 tentatives maximum par problème, puis escalade.
- 1 revue contradictoire pour toute décision structurante.
- Timebox par phase : à fixer avec le dirigeant, pas à inventer.
- Tout blocage de plus d'une session est consigné dans le handoff.

## Ce que ce plan ne promet pas

- Il ne garantit ni revenus, ni succès commercial.
- Il ne suppose aucun agent déjà opérationnel.
- Il ne fixe aucune date de lancement.
