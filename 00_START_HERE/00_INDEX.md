---
titre: "Index général de l'entreprise"
statut: actif
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - index
  - gouvernance
---

# Index général — Entreprise de développement Roblox

> [!important] Point d'entrée
> Ce document est la porte d'entrée du coffre. Toute session d'agent doit le lire avant d'agir, puis lire `HANDOFF.md` et le registre des tâches.

## État réel à la date d'initialisation

- **[FAIT]** Le coffre Obsidian ouvert est `C:\Users\scorp\OneDrive\Documents\Obsidian Vault`. Le dossier `.obsidian` y est présent et la configuration Obsidian désigne ce coffre comme ouvert. Le chemin indiqué dans la mission (`C:\Users\scorp\OneDrive\Documents`) est le **parent** du coffre, pas le coffre lui-même.
- **[FAIT]** Quatre notes préexistantes n'ont pas été modifiées : `Bienvenue.md`, `Sans titre.md`, `Sans titre 1.md`, `Sans titre 2.md`.
- **[FAIT]** Aucun agent autonome, aucune connexion MCP, aucun modèle local et aucun automatisme de production n'est installé ou vérifié à ce stade.
- **[FAIT]** La chaîne Luau (Rojo, StyLua, Selene, Lune, Luau CLI) n'est pas installée.
- **[HYPOTHÈSE]** Le poste de travail actuel peut servir de base à la production, sous réserve de validation des accès Roblox et des outils.

## Ordre de lecture recommandé

1. [[01_ETAT_INFRASTRUCTURE|État réel de l'infrastructure]]
2. [[02_PLAN_INITIALISATION|Plan d'initialisation]]
3. [[HANDOFF|Transmission de session]]
4. [[PRESENTATION_ENTREPRISE_OBJECTIFS|Présentation et objectifs]]
5. [[ORGANIGRAMME_AGENTS_RESPONSABILITES|Organigramme et responsabilités]]
6. [[REGLES_COMMUNICATION_DELEGATION|Règles de communication et délégation]]
7. [[POLITIQUE_SECURITE_PERMISSIONS|Politique de sécurité et permissions]]
8. [[REGISTRE_TACHES_DEPENDANCES|Tâches et dépendances]]

## Carte des dossiers

| Dossier | Contenu | Propriétaire principal |
|---|---|---|
| `00_START_HERE` | Index, état réel, plan, transmission | Direction technique |
| `01_STRATEGIE` | Vision, objectifs, arbitrages | Direction |
| `02_ORGANISATION` | Rôles, communication, mémoire partagée | Direction technique |
| `03_OUTILS` | Registre des outils et statuts | Direction technique |
| `04_RECHERCHE` | Méthodes de recherche marché | Recherche |
| `05_DIRECTION_ARTISTIQUE` | Méthode DA, charte, moodboards | Direction artistique |
| `06_GAME_DESIGN` | Méthode de design, sélection des concepts | Game design |
| `07_PROJETS_JEUX` | Stratégie Luau, projets, prototypes | Développement |
| `08_QA_SECURITE` | Sécurité, exigences, erreurs | QA et sécurité |
| `09_MARKETING_ECONOMIE` | Acquisition, monétisation éthique | Marketing et économie |
| `10_TACHES` | Registre des tâches | Coordination |
| `11_DECISIONS` | Journal des décisions (ADR) | Direction |
| `12_RAPPORTS` | Rapports de session et d'étape | Documentation |
| `13_PERFORMANCE_HARNESS` | Harness, observabilité, comparaison | Direction technique |
| `TEMPLATES` | Modèles réutilisables | Documentation |
| `ARCHIVES` | Documents obsolètes, jamais supprimés | Documentation |

## Conventions de rédaction

Chaque affirmation doit être étiquetée :

- **[FAIT]** : vérifié par une preuve reproductible (chemin, commande, sortie, capture, commit).
- **[HYPOTHÈSE]** : croyance à tester, avec une méthode de vérification prévue.
- **[OPINION]** : jugement assumé, non démontré.

Statuts autorisés pour les documents : `brouillon`, `actif`, `à valider`, `obsolète`, `archivé`.

Statuts autorisés pour les tâches : `à faire`, `en cours`, `bloqué`, `à revoir`, `terminé`, `abandonné`.

Statuts autorisés pour les outils : `envisagé`, `à tester`, `installé`, `validé`, `rejeté`.

## Règles de gouvernance

1. **Aucune tâche n'est terminée sans preuve** stockée ou référencée dans le coffre.
2. **Aucune dépense, publication, modification de compte ou connexion externe** sans autorisation humaine explicite.
3. **Aucun secret** (mot de passe, cookie `.ROBLOSECURITY`, clé API, token) dans le coffre, les journaux ou les rapports.
4. **Un seul rédacteur par fichier** à un instant donné ; les journaux sont en ajout seul.
5. **Ne rien supprimer** : déplacer vers `ARCHIVES` avec une note de contexte.
6. **Séparation auteur / relecteur** pour les décisions importantes.
7. **Boucle de correction limitée** : après 3 tentatives infructueuses, escalade au dirigeant.

## Limites connues

- Le coffre n'est pas un dépôt Git : pas d'historique versionné au-delà de l'historique OneDrive.
- Aucune exécution Luau n'est possible dans l'environnement actuel.
- Les coûts, quotas et consommations de tokens ne sont pas exposés de façon fiable par l'outil ; voir [[JOURNAL_OBSERVABILITE|le journal d'observabilité]].
