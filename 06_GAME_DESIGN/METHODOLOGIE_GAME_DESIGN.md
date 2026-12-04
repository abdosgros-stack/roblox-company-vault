---
titre: "Méthodologie de game design"
statut: actif
proprietaire: "Game design"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - game-design
  - methodologie
---

# Méthodologie de game design

## Objectif

Transformer une intuition en **prototype testable**, avec un périmètre maîtrisé et des critères d'arrêt explicites.

## Principe

**[OPINION]** On ne conçoit pas un jeu complet sur papier. On conçoit une boucle minimale, on la teste, puis on développe ce qui résiste au test.

## Artefacts

| Artefact | Longueur | Contenu |
|---|---|---|
| Concept one-pager | 1 page | Pitch, boucle, public, différenciation, risques |
| GDD léger | 5 à 10 pages | Boucles, progression, économie, social, UI |
| Spécification de prototype | 2 pages | Périmètre, contrôles, états, critères de réussite |
| Plan de playtest | 1 page | Profil des testeurs, tâches, questions, mesures |
| Rapport de playtest | 1 à 2 pages | Observations, verbatims, décisions |

## Structure d'un concept

1. **Titre de travail** et phrase d'accroche.
2. **Public cible** et tranche d'âge.
3. **Fantasy** : ce que le joueur veut ressentir.
4. **Boucle principale** : action → feedback → récompense → motivation à recommencer.
5. **Boucle secondaire** : progression, social ou collection.
6. **Session type** : 3 à 10 minutes.
7. **Différenciation** : une raison claire de jouer à celui-ci plutôt qu'à un autre.
8. **Monétisation** : cosmétique ou confort, jamais pay-to-win.
9. **Périmètre technique** : ce qui est nécessaire pour la première version.
10. **Risques** et hypothèses à tester.

## Boucle principale — test de solidité

Une boucle est solide si :

- l'action est compréhensible en moins de 30 secondes ;
- le feedback est immédiat ;
- la récompense est lisible ;
- la répétition apporte de la variation ;
- l'échec est instructif, pas punitif ;
- le joueur peut expliquer pourquoi il rejoue.

## Première expérience (FTUE)

- Objectif visible dès l'écran d'accueil.
- Une seule action demandée à la fois.
- Tutoriel intégré, pas un mur de texte.
- Récompense rapide dans la première minute.
- Possibilité de sauter le tutoriel.
- Aucune mécanique payante dans le parcours d'apprentissage.

## Progression et économie

- Progression liée au skill ou au temps, pas uniquement à l'argent.
- Monnaie douce gagnable en jouant.
- Monnaie premium optionnelle, cosmétique.
- Prix lisibles, pas de pression artificielle.
- Aucune mécanique de type loot box sans cadre légal et validation humaine.

## Social et rétention

- Raisons de revenir : objectifs, événements, amis, progression.
- Pas de notifications manipulatoires.
- Pas de FOMO agressif.
- Le jeu doit rester agréable en solo si possible.

## Playtest

**Minimum :** 3 testeurs externes, 20 minutes, observation silencieuse.

Mesurer :

- compréhension de l'objectif ;
- temps jusqu'à la première action réussie ;
- points de confusion ;
- envie de rejouer ;
- bugs bloquants.

Ne pas demander « est-ce que vous aimez ? » ; observer et demander « qu'avez-vous essayé de faire ? ».

## Portes de décision

| Porte | Question | Critère |
|---|---|---|
| P1 — Concept | Le pitch tient-il en 30 secondes ? | Compréhensible sans explication |
| P2 — Prototype | La boucle est-elle jouable ? | 3 testeurs terminent une session |
| P3 — Plaisir | Les testeurs veulent-ils rejouer ? | ≥ 50 % (hypothèse) |
| P4 — Production | Peut-on finir avec le budget ? | Périmètre tenable, 0 € |
| P5 — Lancement | Les défauts critiques sont-ils fermés ? | QA signe |

## Règles de documentation

- Une version datée par changement majeur.
- Les hypothèses sont numérotées et testables.
- Les décisions renvoient à une ADR.
- Les mesures brutes sont conservées.
- Aucun « c'est fun » sans observation.

## État actuel

Aucun concept, aucun GDD, aucun prototype n'existe. La méthode est prête, pas le jeu.
