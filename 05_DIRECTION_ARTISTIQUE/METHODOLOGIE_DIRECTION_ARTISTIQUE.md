---
titre: "Méthodologie de direction artistique"
statut: actif
proprietaire: "Direction artistique"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - direction-artistique
  - moodboard
  - charte
---

# Méthodologie de direction artistique

## Objectif

Définir une identité visuelle cohérente, réalisable par une petite équipe et adaptée aux contraintes Roblox (mobile d'abord, assets limités, lisibilité à petite taille), **avant** la production.

## Principe

**[OPINION]** Un style simple, cohérent et lisible vaut mieux qu'un style ambitieux impossible à produire. La DA doit servir le gameplay et la reconnaissance, pas décorer.

## Pipeline

| Étape | Livrable | Critère de sortie |
|---|---|---|
| 1. Brief visuel | Mots-clés, émotions, références interdites | 5 adjectifs et 3 anti-références |
| 2. Recherche | 15 à 30 références publiques datées | Sources et licences notées |
| 3. Comparaison | Tableau de styles, forces/faiblesses | 3 directions crédibles |
| 4. Moodboard | 1 planche par direction | Lisible et sourcée |
| 5. Choix | Direction retenue + justification | Validation humaine |
| 6. Charte | Palette, formes, typo, lumière, UI | Document utilisable par un dev |
| 7. Test | Écran ou asset jouet dans Roblox | Lisibilité mobile vérifiée |

## Recherche de références

Sources publiques possibles : pages Roblox, portfolios d'artistes, ArtStation, Behance, Pinterest, banques d'images libres, captures de jeux.

Pour chaque référence, consigner :

- URL et date ;
- auteur si connu ;
- licence ou statut juridique ;
- ce qui est repris : **principe** (couleur, composition, ambiance), pas l'asset ;
- interdiction de réutilisation directe sans licence.

## Structure d'un moodboard

1. **Intention** : 3 phrases.
2. **Palette** : 5 à 7 couleurs avec codes hexadécimaux.
3. **Formes** : langage visuel (arrondi, anguleux, organique).
4. **Lumière** : heure, contraste, saturation.
5. **Matières** : bois, métal, néon, tissu, etc.
6. **UI** : style des boutons, icônes, typographie.
7. **Références** : 6 à 12 images sourcées.
8. **Anti-exemples** : ce qu'on ne veut pas.

## Charte graphique minimale

- Palette principale et secondaire (codes hexadécimaux).
- Règles de contraste et d'accessibilité.
- Formes et proportions.
- Typographies (libres de droits ou intégrées à Roblox).
- Style d'icônes et d'UI.
- Ambiances et éclairage par zone.
- Règles d'animation et de feedback.
- Do / Don't visuels.
- Contraintes techniques : résolution des textures, nombre de matériaux, budget de particules.

## Contraintes Roblox

- Lisibilité sur écran mobile et vignette de petite taille.
- Éviter les textures lourdes et les effets coûteux.
- Penser LOD, répétition et modularité des assets.
- Vérifier la cohérence des éclairages entre Studio et appareils.
- Respecter les règles Roblox sur le contenu et les assets.
- Ne pas utiliser d'assets dont les droits ne sont pas clairs.

## Génération d'images par IA

- **[FAIT]** Un outil de génération d'images est disponible dans la session, mais son usage n'a pas été testé.
- **[HYPOTHÈSE]** Il peut accélérer les moodboards, pas remplacer la charte.
- **Règles** : ne pas imiter un artiste vivant identifiable ; vérifier les droits d'usage commercial ; étiqueter les images générées ; ne pas les publier sans revue ; ne pas s'en servir comme asset final sans validation.

## Portes de validation

1. **Brief validé** par le game design et la direction.
2. **Moodboard validé** par le dirigeant.
3. **Charte validée** avant tout asset de production.
4. **Test de lisibilité** réussi sur mobile.
5. **Revue de cohérence** avant lancement.

## Livrables

- `BRIEF_VISUEL.md`
- `RECHERCHE_REFERENCES.md`
- `MOODBOARD_01.md` (etc.)
- `CHARTE_GRAPHIQUE.md`
- `SPECS_ASSETS.md`
- `JOURNAL_DA.md`

## Ce qui n'est pas encore fait

Aucune référence n'a été collectée, aucun moodboard n'a été produit, aucune charte n'existe. Ce document décrit la méthode, pas un résultat.
