---
titre: "Registre des tâches et dépendances"
statut: actif
proprietaire: "Documentation et opérations"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - taches
  - dependances
  - coordination
---

# Registre des tâches et dépendances

> [!note] Règles
> Une tâche n'est `terminé` que si ses critères d'acceptation sont satisfaits **et** qu'une preuve est référencée. Un agent revendique la tâche avant de commencer (`en cours`, session, date). Aucune tâche ne peut être marquée terminée par le seul fait d'avoir été commencée.

## Légende

- **Statut :** à faire, en cours, bloqué, à revoir, terminé, abandonné.
- **Preuve :** chemin de fichier, commande, sortie, capture ou rapport.

## Tâches

| ID | Tâche | Responsable | Dépend de | Statut | Critère d'acceptation | Preuve |
|---|---|---|---|---|---|---|
| T-001 | Vérifier le chemin réel du coffre Obsidian | Direction technique | — | terminé | `.obsidian` identifié, coffre ouvert confirmé | `00_START_HERE/01_ETAT_INFRASTRUCTURE.md` |
| T-002 | Créer l'architecture documentaire (16 dossiers) | Documentation | T-001 | terminé | Tous les dossiers et documents fondateurs présents | Inventaire final |
| T-003 | Revue humaine des documents fondateurs | Dirigeant | T-002 | à faire | Validation écrite ou corrections listées | Décision dans le journal |
| T-004 | Autoriser ou refuser l'installation de la chaîne Luau gratuite | Dirigeant | T-003 | à faire | Décision explicite, outils listés | ADR / journal |
| T-005 | Vérifier le compte Roblox et l'état de Studio (sans modifier) | Direction technique + humain | T-003 | bloqué | Compte de test identifié, permissions notées | Rapport de vérification |
| T-006 | Installer et tester Rojo, StyLua, Selene, Luau/Lune | Développement | T-004 | bloqué | Versions et tests jouets consignés | Registre des outils |
| T-007 | Recherche concurrentielle (2 à 3 genres) | Recherche | T-003 | à faire | Matrice datée + sources | `04_RECHERCHE/` |
| T-008 | Recherche visuelle et moodboards | DA | T-003 | à faire | 3 directions sourcées | `05_DIRECTION_ARTISTIQUE/` |
| T-009 | Rédiger 3 concepts d'une page | Game design | T-007 | à faire | 3 fiches complètes | `06_GAME_DESIGN/` |
| T-010 | Noter et sélectionner un concept | Game design + Direction | T-009 | à faire | Grille appliquée, décision motivée | Fiche de score + ADR |
| T-011 | Spécifier le prototype | Game design + Dev | T-010, T-008 | à faire | Périmètre, contrôles, critères | Spec de prototype |
| T-012 | Construire le prototype jouable | Développement | T-006, T-011 | à faire | Boucle de 3 à 5 min jouable | Build + instructions |
| T-013 | Playtest externe (3 testeurs) | QA + Game design | T-012 | à faire | Observations et mesures consignées | Rapport de playtest |
| T-014 | Passe QA et sécurité | QA et sécurité | T-012 | à faire | 0 défaut critique, remotes testées | Rapport QA |
| T-015 | Configurer CI et tests de régression | Développement | T-006 | à faire | Lint, types, tests exécutés | Logs CI |
| T-016 | Plan marketing et assets de lancement | Marketing | T-010 | à faire | Fiche, visuels, calendrier | Dossier marketing |
| T-017 | Décision go/no-go de lancement | Dirigeant | T-013, T-014, T-016 | à faire | Autorisation écrite | Journal des décisions |
| T-018 | Rétrospective post-lancement | Direction | T-017 | à faire | Données réelles et décisions | Rapport |

## Chemin critique

```text
T-003 → T-004 → T-006 → T-012 → T-013/T-014 → T-017
T-003 → T-007 → T-009 → T-010 → T-011 → T-012
T-003 → T-008 → T-011
```

## Blocages actuels

| Blocage | Tâches affectées | Responsable | Condition de levée |
|---|---|---|---|
| Validation humaine des documents | T-003 et suivantes | Dirigeant | Revue et décision écrite |
| Autorisation d'installation | T-004, T-006 | Dirigeant | Décision explicite |
| Compte Roblox non vérifié | T-005, T-012+ | Humain | Vérification sans modification |
| Absence de runtime Luau | T-006, T-012, T-015 | Direction technique | Outils installés et validés |

## Historique des statuts

| Date | Tâche | Ancien | Nouveau | Par | Note |
|---|---|---|---|---|---|
| 2026-12-03 | T-001 | — | terminé | Session d'initialisation | Preuve infra |
| 2026-12-03 | T-002 | — | terminé | Session d'initialisation | Preuve inventaire |
| 2026-12-03 | T-003 | — | à faire | Session d'initialisation | En attente humaine |
| 2026-12-03 | T-005 | — | bloqué | Session d'initialisation | Nécessite humain |
