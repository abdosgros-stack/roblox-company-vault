---
titre: "Règles de communication et de délégation"
statut: à valider
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - organisation
  - communication
  - delegation
---

# Règles de communication et de délégation

## Principe

La communication est **asynchrone, écrite et traçable**. Le coffre Obsidian est la source de vérité. Une décision qui n'est pas écrite n'existe pas pour les agents suivants.

## Canaux autorisés

| Besoin | Canal | Règle |
|---|---|---|
| État courant | `00_START_HERE/HANDOFF.md` | Mis à jour en fin de session |
| Tâches | `10_TACHES/REGISTRE_TACHES_DEPENDANCES.md` | Une ligne par tâche, statut explicite |
| Décisions | `11_DECISIONS/JOURNAL_DECISIONS.md` | ADR numérotée, jamais réécrite (on la supersède) |
| Alertes et leçons | `08_QA_SECURITE/REGISTRE_ERREURS_LECONS.md` | Ajout seul |
| Mesures | `13_PERFORMANCE_HARNESS/JOURNAL_OBSERVABILITE.md` | Ajout seul |
| Rapports | `12_RAPPORTS/` | Un fichier par étape ou session |
| Documentation | Dossiers thématiques | Un rédacteur par fichier |
| Urgence sensible | Message au dirigeant | Résumé + risque + options + recommandation |

## Format d'un message de délégation

Tout mandat donné à un agent contient :

1. **Contexte** : pourquoi la tâche existe.
2. **Objectif** : résultat attendu, formulé de façon vérifiable.
3. **Périmètre** : fichiers et dossiers autorisés.
4. **Interdictions** : actions hors périmètre, dépenses, publications, secrets.
5. **Contraintes** : temps, outils, budget, style.
6. **Critères d'acceptation** : preuves attendues.
7. **Dépendances** : tâches ou validations préalables.
8. **Format de retour** : rapport, chemin des preuves, questions ouvertes.

Un mandat incomplet doit être clarifié avant exécution, pas complété par supposition.

## Vocabulaire de statut

- **à faire** : défini, non commencé.
- **en cours** : travail actif, périmètre verrouillé.
- **bloqué** : dépendance ou décision manquante ; préciser laquelle.
- **à revoir** : livrable produit, en attente de revue.
- **terminé** : critères satisfaits **et** preuves référencées.
- **abandonné** : arrêté, raison consignée.

Interdiction d'utiliser « fait », « OK », « prêt » sans statut et preuve.

## Règles de délégation

1. **Délégation avec droit de refus** : un agent peut refuser une tâche dangereuse, illégale ou hors budget, en expliquant pourquoi.
2. **Pas de sous-délégation silencieuse** : si un agent confie une partie à un autre, il le consigne et reste responsable du résultat.
3. **Périmètre fichier explicite** : aucun agent ne modifie un fichier hors de son périmètre sans accord.
4. **Pas de décision par improvisation** : une ambiguïté bloquante remonte au dirigeant.
5. **Boucle courte** : 3 tentatives maximum, puis escalade avec traces.
6. **Retour obligatoire** : même en cas d'échec, produire un compte rendu factuel.

## Revue contradictoire

Pour les décisions importantes :

- le relecteur reçoit le livrable **et** les critères d'acceptation ;
- il doit chercher activement les erreurs, pas confirmer ;
- il produit au moins une objection ou confirme explicitement qu'il n'en a pas ;
- la revue est consignée dans le journal des décisions ou le rapport.

## Escalade vers le dirigeant

Format court :

```
SUJET :
FAIT(S) :
RISQUE :
OPTIONS (avec coût et impact) :
RECOMMANDATION :
DÉCISION DEMANDÉE :
```

L'escalade est obligatoire pour : publication, dépense, compte, secret, connexion externe, suppression de données, conflit de droits, défaut critique non résolu.

## Gestion des conflits

1. Priorité aux faits et aux preuves.
2. En cas de désaccord persistant, documenter les deux positions.
3. Le dirigeant tranche ; la décision est consignée.
4. Ne jamais « écraser » silencieusement une position contraire.

## Anti-patterns interdits

- Affirmer qu'une action a été faite sans preuve.
- Modifier plusieurs fois le même journal sans trace.
- Utiliser le chat comme seule mémoire.
- Publier ou connecter un service « pour tester ».
- Contourner une validation par une autre voie.
- Masquer un échec par une reformulation.
