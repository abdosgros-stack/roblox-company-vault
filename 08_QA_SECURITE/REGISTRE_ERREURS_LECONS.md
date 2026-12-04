---
titre: "Registre des erreurs et leçons apprises"
statut: actif
proprietaire: "QA et sécurité"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - erreurs
  - lecons
  - incident
---

# Registre des erreurs et leçons apprises

> [!note] Règle
> Ce registre est en **ajout seul**. On ne réécrit pas une entrée : on ajoute un suivi daté. Aucun secret ne doit y figurer.

## Format

| ID | Date | Contexte | Erreur / écart | Impact | Cause probable | Correctif | Leçon | Statut |
|---|---|---|---|---|---|---|---|---|

## Entrées

### E-001 — Chemin du coffre inexact

- **Date :** 2026-12-03
- **Contexte :** initialisation documentaire.
- **Écart :** la mission indiquait `C:\Users\scorp\OneDrive\Documents` comme coffre Obsidian.
- **Constat :** ce dossier ne contient pas `.obsidian` ; c'est le parent du coffre.
- **Impact :** risque de créer les dossiers hors du coffre, donc invisibles dans Obsidian.
- **Cause probable :** confusion entre le dossier Documents et le dossier du coffre.
- **Correctif :** vérification de la configuration Obsidian ; utilisation de `C:\Users\scorp\OneDrive\Documents\Obsidian Vault`.
- **Leçon :** toujours vérifier la présence de `.obsidian` et la configuration avant d'écrire.
- **Statut :** résolu.

### E-002 — Absence de coffre à la racine indiquée

- **Date :** 2026-12-03
- **Constat :** `Documents` contient 13 entrées, dont un dossier `Obsidian Vault` créé récemment.
- **Impact :** aucun si le vrai coffre est identifié.
- **Correctif :** lecture de `%APPDATA%\obsidian\obsidian.json`, qui désigne `...\Documents\Obsidian Vault` comme coffre ouvert.
- **Leçon :** la configuration de l'application est une preuve plus fiable qu'un chemin supposé.
- **Statut :** résolu.

### E-003 — Affichage console des accents

- **Date :** 2026-12-03
- **Contexte :** vérification du fichier de test.
- **Constat :** la console PowerShell 5.1 affiche `r�ussi` pour un contenu UTF-8 correct.
- **Impact :** cosmétique ; risque de fausse alerte.
- **Correctif :** comparaison programmatique en UTF-8 (`-ceq`), résultat `True`.
- **Leçon :** ne pas conclure à une corruption sur la seule sortie console.
- **Statut :** résolu.

### E-004 — `npm.ps1` bloqué par la stratégie d'exécution

- **Date :** 2026-12-03
- **Contexte :** inventaire des outils.
- **Constat :** `npm -v` échoue ; `npm.cmd -v` renvoie 11.21.3.
- **Impact :** les scripts PowerShell utilisant `npm` peuvent échouer.
- **Cause probable :** politique d'exécution Windows.
- **Correctif temporaire :** utiliser `npm.cmd`.
- **Correctif durable :** décision humaine sur la politique PowerShell, sans contournement non documenté.
- **Leçon :** tester la variante `.cmd` avant de déclarer un outil absent.
- **Statut :** contourné, à décider.

### E-005 — Aucun runtime Luau

- **Date :** 2026-12-03
- **Constat :** `luau`, `lune`, `stylua`, `selene`, `rojo` absents.
- **Impact :** impossible d'exécuter, formater ou tester du Luau hors Studio.
- **Correctif prévu :** installation gratuite après autorisation (phase 3).
- **Leçon :** ne pas promettre de tests Luau tant que la chaîne n'existe pas.
- **Statut :** ouvert.

### E-006 — Caractères non français dans un document

- **Date :** 2026-12-03
- **Contexte :** rédaction de `PRESENTATION_ENTREPRISE_OBJECTIFS.md`.
- **Constat :** le mot « testé » contenait des caractères chinois parasites.
- **Impact :** faible, document non publié.
- **Correctif :** correction immédiate et relecture.
- **Leçon :** relire chaque document après écriture ; une génération fluide peut contenir des artefacts.
- **Statut :** résolu.

## Statistiques

| Statut | Nombre |
|---|---|
| Résolu | 4 |
| Contourné | 1 |
| Ouvert | 1 |

## Leçons transverses

1. Vérifier avant d'écrire, surtout quand un chemin est fourni de mémoire.
2. Distinguer un défaut réel d'un artefact d'affichage.
3. Ne jamais déclarer un outil installé sans commande de vérification.
4. Consigner les contournements : un workaround non documenté devient une dette.
5. Relire le contenu produit, pas seulement le code de statut de l'outil.
