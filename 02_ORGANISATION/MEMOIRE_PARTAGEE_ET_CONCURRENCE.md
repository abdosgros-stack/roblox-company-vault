---
titre: "Mémoire partagée et limitation des modifications concurrentes"
statut: actif
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - memoire
  - concurrence
  - handoff
---

# Mémoire partagée et limitation des modifications concurrentes

## Source de vérité

**[FAIT]** Le coffre `C:\Users\scorp\OneDrive\Documents\Obsidian Vault` est la mémoire partagée. Tous les agents autorisés lisent les mêmes fichiers ; aucun ne maintient une copie parallèle faisant autorité.

## Ce que contient la mémoire

| Type | Emplacement | Règle d'écriture |
|---|---|---|
| Index et état | `00_START_HERE/` | Mise à jour datée |
| Stratégie | `01_STRATEGIE/` | Révision avec ADR |
| Rôles et règles | `02_ORGANISATION/` | Validation humaine |
| Outils | `03_OUTILS/` | Statut + preuve |
| Recherche | `04_RECHERCHE/` | Sources et dates |
| DA | `05_DIRECTION_ARTISTIQUE/` | Références licites |
| Design | `06_GAME_DESIGN/` | Versions datées |
| Projets | `07_PROJETS_JEUX/` | Un dossier par jeu |
| QA / sécurité | `08_QA_SECURITE/` | Ajout seul pour erreurs |
| Marketing / économie | `09_MARKETING_ECONOMIE/` | Hypothèses explicites |
| Tâches | `10_TACHES/` | Une ligne par tâche |
| Décisions | `11_DECISIONS/` | ADR immuables |
| Rapports | `12_RAPPORTS/` | Un fichier par rapport |
| Harness | `13_PERFORMANCE_HARNESS/` | Mesures datées |
| Modèles | `TEMPLATES/` | Copier, ne pas modifier le modèle |
| Archives | `ARCHIVES/` | Déplacement, jamais suppression |

## Protocole d'écriture

1. **Lire avant d'écrire** : index, handoff, tâche concernée, fichier cible.
2. **Vérifier l'existence** du fichier cible pour éviter un écrasement.
3. **Réclamer la tâche** dans le registre (statut `en cours`, agent/session, date).
4. **Annoncer le périmètre** : liste des fichiers qui seront modifiés.
5. **Écrire** de façon atomique : un fichier à la fois, contenu complet.
6. **Vérifier** : relire, comparer, référencer la preuve.
7. **Libérer** : mettre à jour le statut et le handoff.

## Convention de nommage

- Dossiers : `NN_THEME` en majuscules.
- Fichiers : `SUJET_EN_MAJUSCULES.md`, sans espaces.
- Date dans les rapports : `AAAA-MM-JJ`.
- ADR : `ADR-0001-titre-court.md` ou entrée numérotée dans le journal.
- Un fichier = un sujet ; éviter les fourre-tout.

## En-tête minimal

```yaml
---
titre: "..."
statut: brouillon | actif | à valider | obsolète | archivé
proprietaire: "..."
derniere_maj: AAAA-MM-JJ
version: "0.1"
tags: []
---
```

## Limitation des modifications concurrentes

**[FAIT]** Aucun verrou technique multi-agents n'est installé. La limitation repose sur des conventions.

- **Un seul rédacteur par fichier** à la fois.
- **Revendication explicite** dans le registre des tâches avant toute modification.
- **Fichiers journaux en ajout seul** : on ajoute une entrée datée, on ne réécrit pas l'historique.
- **Décisions immuables** : une ADR acceptée est supersédée, pas réécrite.
- **Handoff obligatoire** en fin de session : état, fichiers touchés, prochaines étapes, blocages.
- **Conflit détecté** : arrêter l'écriture, conserver les deux versions, escalader.

## HANDOFF

Le fichier `00_START_HERE/HANDOFF.md` contient :

1. Date et session.
2. Ce qui a été fait, avec preuves.
3. Ce qui n'a pas été fait.
4. État des tâches.
5. Blocages et décisions en attente.
6. Prochaine action recommandée.
7. Fichiers modifiés.

Modèle : `TEMPLATES/HANDOFF_TEMPLATE.md`.

## Sauvegarde et intégrité

- **[FAIT]** Le coffre est dans OneDrive, qui fournit un historique de versions.
- **[HYPOTHÈSE]** Cet historique suffit au démarrage ; à vérifier avant de dépendre de lui.
- **Recommandation** : initialiser un dépôt Git du code dans un dossier distinct, pas le coffre entier, pour éviter les conflits de sync.
- **Interdit** : stocker des secrets dans le coffre, même dans une note privée.

## Accès

- Lecture : tous les agents autorisés sur les documents non sensibles.
- Écriture : selon le rôle et le périmètre de la tâche.
- Validation : humaine pour les documents `à valider` et les actions sensibles.
- Révocation : le dirigeant peut retirer un accès à tout moment ; la décision est consignée.

## Limites actuelles

- Pas de authentification par agent.
- Pas de journal technique d'accès.
- Pas de merge automatique.
- Pas de test d'intégrité documentaire automatisé.

Ces limites sont à traiter en phase 3, après autorisation.
