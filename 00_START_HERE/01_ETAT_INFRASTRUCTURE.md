---
titre: "État réel de l'infrastructure"
statut: actif
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - infrastructure
  - etat-des-lieux
---

# État réel de l'infrastructure

> [!warning] Portée
> Ce document décrit **uniquement ce qui a été vérifié** le 2026-12-03. Tout élément non testé est marqué « non vérifié » et ne doit pas être présenté comme opérationnel.

## Synthèse

**[FAIT]** L'infrastructure actuelle est une **base documentaire** dans un coffre Obsidian, plus un poste Windows disposant de quelques outils génériques. Elle ne constitue pas encore une usine de production Roblox : aucun agent spécialisé déployé, aucun pipeline, aucune connexion externe, aucun test Luau exécuté.

## Inventaire vérifié

| Composant | État | Preuve | Conséquence |
|---|---|---|---|
| Coffre Obsidian | Opérationnel | `C:\Users\scorp\OneDrive\Documents\Obsidian Vault\.obsidian` présent ; coffre ouvert dans la config Obsidian | Mémoire partagée disponible |
| Notes existantes | 4 notes | `Bienvenue.md`, `Sans titre*.md` | Non modifiées |
| OpenCode | Session active | Session courante, workspace `C:\Roblox-Company` | Un agent peut lire/écrire des fichiers et lancer PowerShell |
| PowerShell | 5.1.26100.9818 | `$PSVersionTable.PSVersion` | Automatisation locale possible |
| Git | 2.56.1.windows.2 | `git --version` | Versionnement possible, non initialisé ici |
| Node.js | v24.23.0 | `node -v` | Outillage JS possible |
| npm | 11.21.3 via `npm.cmd` | `npm.cmd -v` ; `npm.ps1` bloqué par la stratégie d'exécution | Utiliser `npm.cmd` ou ajuster la politique avec accord humain |
| Python | 3.14.8 | `python --version` | Scripts locaux possibles |
| Roblox Studio | 0.722.0.7221024 | `RobloxStudioBeta.exe` détecté | Studio installé, aucun test de projet effectué |
| Rojo | Absent | `Get-Command rojo` vide | Sync de projet non disponible |
| Wally | Absent | `Get-Command wally` vide | Gestion de paquets Luau non disponible |
| StyLua | Absent | `Get-Command stylua` vide | Formatage non automatisé |
| Selene | Absent | `Get-Command selene` vide | Lint non automatisé |
| Luau CLI / Lune | Absents | `Get-Command luau`, `lune` vides | Pas d'exécution Luau hors Studio |
| Connexions MCP | Non configurées / non vérifiées | Aucune configuration examinée | Aucun service externe connecté |
| Agents spécialisés | Aucun déployé | Aucun orchestrateur ni registre d'agents | Les 9 rôles sont des responsabilités, pas des processus actifs |
| Automatisations planifiées | Aucune créée | Aucun planificateur vérifié | Pas de travail autonome récurrent |
| Dépôt du projet | Aucun | `C:\Roblox-Company` vide et non Git | Pas d'historique de code |
| Compte Roblox / Open Cloud | Non vérifié | Aucun accès testé | Publication et DataStores impossibles à ce stade |
| Secrets stockés | Aucun | Aucun fichier de credentials créé | Conforme à la politique |

## Ce qui n'existe pas encore

- Une équipe de neuf modèles ou neuf processus tournant en parallèle.
- Un orchestrateur avec files d'attente, verrous et reprise sur erreur.
- Une CI (GitHub Actions ou équivalent) exécutant lint, typage et tests.
- Un harness de comparaison de modèles avec mesures réelles.
- Un pipeline d'assets graphiques ou audio.
- Une chaîne de publication Roblox, même en test.
- Une sauvegarde indépendante du coffre autre que OneDrive.

## Risques immédiats

| Risque | Impact | Mitigation actuelle |
|---|---|---|
| Confondre documentation et capacité opérationnelle | Promesses non tenues | Étiquettes FAIT/HYPOTHÈSE/OPINION et preuves obligatoires |
| Écrire dans le mauvais dossier | Notes dispersées, coffre incohérent | Chemin réel documenté et vérifié |
| Modifications concurrentes | Écrasement de contenu | Un rédacteur par fichier, journaux en ajout seul |
| Outils manquants | Impossible de tester le Luau | Statut « à tester » et demande d'autorisation avant installation |
| Secrets exposés | Compromission de compte | Interdiction stricte, aucune collecte de credentials |

## Prochaines vérifications (lecture seule d'abord)

1. Vérifier la version et l'état de connexion de Roblox Studio, sans publier.
2. Vérifier l'existence d'un compte Roblox de test et ses permissions, sans modifier le compte.
3. Vérifier la présence d'outils Luau dans des emplacements non standards.
4. Décider, avec le dirigeant, de la procédure d'installation gratuite de la chaîne Luau.
5. Initialiser un dépôt Git pour le code, distinct du coffre documentaire.

Ces vérifications sont des tâches du registre ; aucune n'est présumée faite.
