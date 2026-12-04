---
titre: "Journal des décisions (ADR)"
statut: actif
proprietaire: "Direction"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - decisions
  - adr
  - gouvernance
---

# Journal des décisions

> [!important] Règle
> Une décision acceptée est **immuable**. Pour la changer, on crée une nouvelle ADR qui la supersède et on met à jour son statut. Chaque décision indique les faits, les options, la décision et les conséquences.

## Index

| ID | Titre | Statut | Date |
|---|---|---|---|
| ADR-0001 | Utiliser le coffre Obsidian réel | Acceptée | 2026-12-03 |
| ADR-0002 | Budget strictement nul | Acceptée | 2026-12-03 |
| ADR-0003 | Aucune connexion externe ni installation pendant l'initialisation | Acceptée | 2026-12-03 |
| ADR-0004 | Portes d'approbation humaine | Acceptée | 2026-12-03 |
| ADR-0005 | Preuve obligatoire avant clôture | Acceptée | 2026-12-03 |
| ADR-0006 | Un rédacteur par fichier, journaux en ajout seul | Acceptée | 2026-12-03 |
| ADR-0007 | Documentation en français, identifiants ASCII | Acceptée | 2026-12-03 |

---

## ADR-0001 — Utiliser le coffre Obsidian réel

- **Date :** 2026-12-03
- **Statut :** Acceptée
- **Contexte :** la mission indiquait `C:\Users\scorp\OneDrive\Documents` comme coffre. Ce dossier ne contient pas `.obsidian`. La configuration Obsidian désigne `C:\Users\scorp\OneDrive\Documents\Obsidian Vault` comme coffre ouvert.
- **Options :**
  1. Créer la structure dans `Documents` (hors coffre).
  2. Utiliser `Documents\Obsidian Vault` (coffre réel).
  3. Déplacer le coffre (risqué, inutile).
- **Décision :** option 2.
- **Conséquences :** les notes sont visibles dans Obsidian ; aucun déplacement de note ; le chemin réel est documenté dans l'index et l'état de l'infrastructure.

## ADR-0002 — Budget strictement nul

- **Date :** 2026-12-03
- **Statut :** Acceptée
- **Contexte :** contrainte absolue de la mission.
- **Décision :** aucun abonnement, API payante, essai avec carte, achat automatique ou dépense, même minime, sans autorisation humaine explicite.
- **Conséquences :** priorité aux outils libres et aux offres gratuites sans carte ; toute exception passe par une ADR et une validation humaine.

## ADR-0003 — Aucune connexion externe ni installation pendant l'initialisation

- **Date :** 2026-12-03
- **Statut :** Acceptée
- **Contexte :** la mission demande un plan et des documents, pas une mise en service.
- **Décision :** ne connecter aucun service, ne télécharger aucun logiciel, ne lancer aucune installation pendant cette phase.
- **Conséquences :** les outils sont au statut « envisagé » ou « à tester » ; les capacités non vérifiées ne sont pas présentées comme disponibles.

## ADR-0004 — Portes d'approbation humaine

- **Date :** 2026-12-03
- **Statut :** Acceptée
- **Contexte :** risque d'action irréversible ou coûteuse.
- **Décision :** autorisation humaine écrite, datée et limitée pour : publication, dépense, modification de compte, connexion externe, installation, suppression de données, partage de données.
- **Conséquences :** une autorisation générale ne couvre pas les actions futures ; chaque action sensible est tracée.

## ADR-0005 — Preuve obligatoire avant clôture

- **Date :** 2026-12-03
- **Statut :** Acceptée
- **Contexte :** risque de déclarations non vérifiées.
- **Décision :** une tâche n'est terminée que si un artefact vérifiable est référencé (fichier, commande, sortie, capture, commit, rapport).
- **Conséquences :** les statuts « fait » sans preuve sont invalides ; la revue peut rouvrir une tâche.

## ADR-0006 — Un rédacteur par fichier, journaux en ajout seul

- **Date :** 2026-12-03
- **Statut :** Acceptée
- **Contexte :** plusieurs agents peuvent lire et écrire le même coffre.
- **Décision :** un seul rédacteur par fichier à la fois ; les journaux (erreurs, observabilité) sont en ajout seul ; les décisions sont supersédées, pas réécrites.
- **Conséquences :** moins de conflits ; nécessite une discipline et un handoff en fin de session. Aucun verrou technique n'existe encore.

## ADR-0007 — Documentation en français, identifiants ASCII

- **Date :** 2026-12-03
- **Statut :** Acceptée
- **Contexte :** cohérence de lecture et compatibilité des liens.
- **Décision :** contenu en français ; noms de fichiers en majuscules, sans accents ni espaces ; liens Obsidian avec le nom exact du fichier.
- **Conséquences :** lisibilité et robustesse ; les accents restent dans le corps du texte.

---

## Modèle pour une nouvelle décision

Voir `TEMPLATES/DECISION_TEMPLATE.md`. Toute nouvelle ADR reçoit le numéro suivant et n'écrase jamais une entrée existante.
