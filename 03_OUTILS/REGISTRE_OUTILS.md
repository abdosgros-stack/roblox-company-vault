---
titre: "Registre des outils"
statut: actif
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - outils
  - registre
---

# Registre des outils

> [!important] Lecture
> Statuts autorisés : **envisagé**, **à tester**, **installé**, **validé**, **rejeté**. « Installé » ne veut pas dire « validé » : la validation exige un test réel avec preuve. Aucune installation n'a été effectuée dans cette phase.

## Outils validés

| Outil | Usage | Version / preuve | Coût | Décision |
|---|---|---|---|---|
| Obsidian | Mémoire partagée | Coffre `.obsidian` ouvert ; AppID `md.obsidian` | 0 € | Validé |
| PowerShell | Automatisation locale | 5.1.26100.9818 ; commandes exécutées | 0 € | Validé |
| Navigateur intégré OpenCode | Lecture de pages, vérifications | Disponible dans la session | 0 € | Validé pour lecture |

## Outils installés, non encore validés en production

| Outil | Usage | Version / preuve | Coût | Prochaine action |
|---|---|---|---|---|
| OpenCode | Agent et édition de fichiers | Session active ; workspace `C:\Roblox-Company` | 0 € (modèle gratuit annoncé) | Tester un flux complet avec preuves |
| Git | Versionnement | 2.56.1.windows.2 | 0 € | Initialiser un dépôt de code dédié |
| Node.js | Outillage JS | v24.23.0 | 0 € | Tester un script jetable |
| npm | Paquets JS | 11.21.3 via `npm.cmd` ; `npm.ps1` bloqué | 0 € | Documenter le contournement ou corriger la politique |
| Python | Scripts locaux | 3.14.8 | 0 € | Tester un script de vérification |
| Roblox Studio | Édition et test local | 0.722.0.7221024 | 0 € | Ouvrir un projet jouet, sans publier |

## Outils à tester (candidats prioritaires)

| Outil | Usage | Statut | Coût | Conditions |
|---|---|---|---|---|
| Rojo | Synchronisation projet ↔ Studio | À tester | 0 € | Installation autorisée, test sur projet jouet |
| Wally | Paquets Luau | À tester | 0 € | Vérifier nécessité réelle |
| StyLua | Formatage Luau | À tester | 0 € | Test sur fichier exemple |
| Selene | Lint Luau | À tester | 0 € | Règles Roblox à configurer |
| Luau CLI | Analyse et exécution | À tester | 0 € | Vérifier licence et binaires |
| Lune | Runtime Luau hors Studio | À tester | 0 € | Vérifier compatibilité |
| TestEZ | Tests unitaires Roblox | À tester | 0 € | Intégration dans le projet |
| Jest-Lua | Tests unitaires Luau | À tester | 0 € | Comparer avec TestEZ |
| GitHub (compte gratuit) | Hébergement de code | Envisagé | 0 € | Accord humain, pas de dépôt public sans revue |
| GitHub Actions | CI gratuite | Envisagé | 0 € | Vérifier quotas du plan gratuit |
| Web search / fetch | Recherche publique | À tester | 0 € | Respect des conditions des sites |
| Génération d'images | Moodboards et concepts | À tester | 0 € | Vérifier droits et usages commerciaux |
| Génération de vidéos | Prototypes marketing | Envisagé | 0 € | Vérifier droits et qualité |

## Outils créatifs envisagés

| Outil | Usage | Statut | Coût | Remarque |
|---|---|---|---|---|
| Blender | Modélisation 3D | Envisagé | 0 € | Licence libre ; vérifier version |
| Krita | Peinture 2D | Envisagé | 0 € | Licence libre |
| GIMP | Retouche 2D | Envisagé | 0 € | Licence libre |
| Inkscape | Vectoriel | Envisagé | 0 € | Licence libre |
| OBS Studio | Captation vidéo | Envisagé | 0 € | Licence libre |
| Figma (offre gratuite) | Maquettes UI | Envisagé | 0 € | Compte externe, aucune carte |
| Canva (offre gratuite) | Visuels simples | Envisagé | 0 € | Vérifier limites de licence |

## Outils rejetés pour l'instant

| Outil / service | Raison |
|---|---|
| API payantes (LLM, image, audio) | Budget 0 €, carte bancaire interdite |
| Publicité Roblox payante | Dépense |
| Abonnements logiciels | Dépense récurrente |
| Services d'achat de joueurs ou d'engagement | Contraire à l'éthique et aux règles |
| Scrapers non conformes aux conditions d'utilisation | Risque légal et réputationnel |
| Extensions navigateur non vérifiées | Risque de sécurité |
| MCP non audité | Aucune connexion externe sans revue |

## Règles d'ajout d'un outil

1. Décrire le besoin avant l'outil.
2. Vérifier la licence, la source et le coût (0 € obligatoire).
3. Vérifier qu'aucune carte bancaire n'est demandée.
4. Installer uniquement avec autorisation humaine.
5. Tester sur un cas jouet.
6. Consigner version, preuve et résultat.
7. Passer à « validé » seulement après test réussi.

## Dette / points ouverts

- La stratégie d'exécution PowerShell bloque `npm.ps1` ; utiliser `npm.cmd` en attendant une décision.
- Aucun outil Luau n'est installé : la chaîne de test n'existe pas encore.
- Aucun compte GitHub ni CI n'est configuré.
- La génération d'images/vidéos n'a pas été testée ni cadrée juridiquement.
