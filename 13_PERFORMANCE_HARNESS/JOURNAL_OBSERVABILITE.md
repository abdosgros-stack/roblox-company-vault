---
titre: "Journal d'observabilité"
statut: actif
proprietaire: "Direction technique et orchestration"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - observabilite
  - journal
  - metriques
---

# Journal d'observabilité

> [!warning] Portée
> Ce journal consigne les actions **réellement observées**. Les durées non mesurées sont notées « n.m. » (non mesuré). Les tokens et quotas ne sont pas exposés de façon fiable par l'environnement. Aucun secret ni donnée personnelle ne doit y figurer.

## Colonnes

| Champ | Définition |
|---|---|
| Horodatage | Heure locale observée |
| Session | Identifiant de session |
| Tâche | ID du registre |
| Action | Ce qui a été fait |
| Outil | Outil utilisé |
| Résultat | ok / échec / partiel |
| Erreur | Référence au registre des erreurs |
| Durée | Mesurée ou n.m. |
| Quota | Information disponible ou « non exposé » |
| Coût | 0 € sauf mention |
| Décision | ADR ou note |

## Session `init-2026-12-03`

| Horodatage | Tâche | Action | Outil | Résultat | Erreur | Durée | Quota | Coût | Décision |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-03 18:44:31 | T-001 | Vérification du dossier de travail et de PowerShell | Shell | ok | — | n.m. | non exposé | 0 € | — |
| 2026-12-03 18:46 | T-001 | Observation du dossier `Obsidian Vault` (date de dossier) | Shell | ok | — | n.m. | non exposé | 0 € | — |
| 2026-12-03 18:50–18:54 | T-001 | Lecture de la config Obsidian, détection du vrai coffre | Shell | ok | E-001, E-002 | n.m. | non exposé | 0 € | ADR-0001 |
| 2026-12-03 18:54:39 | T-001 | Inventaire des outils et de Studio | Shell | ok | E-004 | n.m. | non exposé | 0 € | — |
| 2026-12-03 18:55–19:02 | T-002 | Création de l'architecture documentaire | Write | ok | E-006 | ~7 min (estimation grossière) | non exposé | 0 € | ADR-0003 |
| 2026-12-03 19:01:58 | T-002 | Contrôle intermédiaire de l'inventaire | Shell | ok | — | n.m. | non exposé | 0 € | — |

## Ce qui est mesuré

- **Coût facturé :** 0 € à ce stade (modèle annoncé gratuit). Non vérifié indépendamment auprès du fournisseur.
- **Tokens :** non exposés par l'interface ; aucune estimation inventée.
- **Quotas :** non exposés ; à surveiller si un service gratuit impose une limite.
- **Durées :** seules les heures d'appel sont fiables ; les durées de rédaction sont estimées et signalées.

## Ce qui n'est pas mesuré

- Temps de réflexion du modèle.
- Nombre exact de tokens d'entrée/sortie.
- Coût réel côté fournisseur.
- Consommation réseau.
- Qualité objective des documents (pas encore de revue humaine).

## Règles d'ajout

1. Ajouter une ligne par action significative.
2. Ne jamais réécrire une ligne passée ; ajouter un suivi.
3. Référencer l'ID d'erreur si applicable.
4. Ne pas inscrire de secret, token, cookie ou donnée personnelle.
5. Distinguer clairement mesure et estimation.

## Tableau de bord minimal (à venir)

| Indicateur | Formule | Fréquence |
|---|---|---|
| Taux de tâches terminées avec preuve | tâches prouvées / tâches terminées | Hebdomadaire |
| Taux de rework | tâches rouvertes / tâches terminées | Hebdomadaire |
| Incidents de sécurité | nombre | Continu |
| Coût | somme des dépenses | Mensuel |
| Délai de correction | temps entre détection et correctif | Par incident |

## Références

- [[REGISTRE_ERREURS_LECONS|Registre des erreurs]]
- [[REGISTRE_TACHES_DEPENDANCES|Registre des tâches]]
- [[PRINCIPES_HARNESS_ENGINEERING|Principes du harness]]
