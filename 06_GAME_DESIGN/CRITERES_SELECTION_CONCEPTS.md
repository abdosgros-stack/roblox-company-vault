---
titre: "Critères de sélection des concepts"
statut: à valider
proprietaire: "Game design"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - game-design
  - decision
  - criteres
---

# Critères de sélection des concepts

## Principe

Sélectionner **un** concept à prototyper parmi trois, avec une grille explicite, pour éviter le choix par enthousiasme.

## Filtres éliminatoires (avant notation)

Un concept est éliminé si :

- il nécessite une dépense ou un actif payant ;
- il repose sur la copie d'une IP, d'un asset ou d'une interface protégée ;
- il exige une équipe ou une infrastructure hors de portée ;
- il contient une mécanique de jeu d'argent, de loot box non encadrée ou de manipulation ;
- il cible un contenu interdit par Roblox ;
- il ne peut pas être testé dans un délai raisonnable ;
- sa monétisation est pay-to-win.

## Grille pondérée

Notation de 1 (très faible) à 5 (très fort).

| Critère | Poids | Question | Note |
|---|---|---|---|
| Plaisir hypothétique | 20 | La boucle donne-t-elle envie de rejouer ? | /5 |
| Faisabilité | 20 | Peut-on prototyper puis livrer avec 0 € et une petite équipe ? | /5 |
| Différenciation | 15 | Pourquoi ce jeu plutôt qu'un concurrent ? | /5 |
| Demande de marché | 15 | Existe-t-il un public visible et accessible ? | /5 |
| Monétisation éthique | 10 | Peut-on gagner de l'argent sans nuire au joueur ? | /5 |
| Faisabilité artistique | 10 | Le style est-il réalisable et cohérent ? | /5 |
| Risque IP / légal | 5 | Le concept est-il original et conforme ? | /5 |
| Risque technique | 5 | Les risques sont-ils identifiables et bornés ? | /5 |
| **Total** | **100** |  | **/5 pondéré** |

Score pondéré = Σ (note × poids) / 100.

## Règles de décision

- **Seuil minimal : 3,5 / 5.**
- **Aucun critère éliminatoire noté ≤ 2.**
- Si deux concepts sont à moins de 0,3 point, le moins risqué techniquement gagne.
- Si aucun concept n'atteint 3,5 : ne pas prototyper, retourner en recherche.
- La décision finale appartient au dirigeant après recommandation argumentée.

## Critères d'abandon (kill criteria)

Arrêter ou pivoter si :

- après 3 itérations, la boucle n'est pas comprise par les testeurs ;
- le prototype dépasse 1,5 fois le périmètre prévu ;
- une faille de sécurité critique n'est pas corrigeable ;
- le coût réel dépasse 0 € ;
- la rétention ou le plaisir mesuré reste sous le seuil après deux playtests ;
- une contrainte légale ou Roblox rend le concept non viable.

## Portefeuille

- Étudier 5 à 10 concurrents.
- Rédiger 3 concepts.
- Noter les 3.
- Prototyper 1 seul.
- Ne pas lancer un deuxième prototype avant la décision sur le premier.

## Modèle de fiche de score

```markdown
## Concept : [nom]
- Pitch :
- Boucle :
- Public :
- Différenciation :
- Risque principal :

| Critère | Poids | Note | Pondéré |
|---|---:|---:|---:|
| Plaisir | 20 |  |  |
| Faisabilité | 20 |  |  |
| Différenciation | 15 |  |  |
| Demande | 15 |  |  |
| Monétisation | 10 |  |  |
| Art | 10 |  |  |
| IP / légal | 5 |  |  |
| Technique | 5 |  |  |
| **Total** | **100** |  |  |

**Décision :** retenu / rejeté / à revoir
**Justification :**
**Hypothèses à tester :**
```

## Données manquantes

À ce stade, aucune donnée de marché n'a été collectée. Les notes de « demande » et de « différenciation » ne pourront pas être attribuées honnêtement avant la recherche de la phase 4.
