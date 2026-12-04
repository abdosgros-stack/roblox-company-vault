---
titre: "Stratégie de développement et de tests Luau"
statut: actif
proprietaire: "Développement Roblox / Luau"
derniere_maj: 2026-12-03
version: "0.1"
tags:
  - luau
  - developpement
  - tests
  - qa
---

# Stratégie de développement et de tests Luau

## État réel

- **[FAIT]** Roblox Studio 0.722.0.7221024 est installé.
- **[FAIT]** Rojo, Wally, StyLua, Selene, Luau CLI, Lune, TestEZ et Jest-Lua ne sont pas installés.
- **[FAIT]** Aucun projet Roblox, aucun dépôt Git de code et aucun test Luau n'existent.
- **[FAIT]** L'environnement actuel ne permet pas d'exécuter du Luau hors Studio.
- **Conséquence :** ce document est une stratégie, pas une chaîne opérationnelle.

## Architecture cible

```text
projet/
├─ default.project.json      # Rojo
├─ src/
│  ├─ client/                # LocalScripts, UI, input
│  ├─ server/                # scripts serveur, services
│  └─ shared/                # modules communs, types, constantes
├─ tests/                    # tests unitaires et d'intégration
├─ assets/                   # sources et exports
├─ docs/                     # documentation technique du jeu
└─ .github/workflows/        # CI gratuite
```

Règles :

- Le serveur est **autoritaire** ; le client ne décide jamais d'un gain, d'un achat ou d'un état persistant.
- `shared` ne contient que du code sûr à exposer au client.
- Aucun secret dans le code ou les assets.
- Un module = une responsabilité.
- Les remotes sont nommées par intention et validées côté serveur.

## Standards de code

- Luau en mode strict autant que possible.
- Types explicites aux frontières (remotes, DataStore, config).
- Pas de variables globales.
- `task.wait` / `task.spawn` plutôt que les fonctions dépréciées.
- Connexions `RBXScriptConnection` stockées et déconnectées.
- Erreurs gérées avec `pcall` aux frontières réseau et stockage.
- Nommage : `PascalCase` pour les modules, `camelCase` pour les variables, `SCREAMING_SNAKE_CASE` pour les constantes.
- Commentaires utiles uniquement ; pas de commentaire qui répète le code.

## Sécurité réseau

Tout `RemoteEvent` / `RemoteFunction` doit :

1. vérifier le type et les bornes de chaque argument ;
2. vérifier les droits du joueur ;
3. limiter la fréquence (rate limit par joueur et par action) ;
4. limiter la taille du payload ;
5. échouer silencieusement ou avec un log serveur, sans exposer d'information ;
6. être testé avec un client malveillant simulé.

## Données persistantes

- Schéma versionné et migrations documentées.
- `pcall` + retries bornés autour des DataStores.
- Pas de données personnelles inutiles.
- Pas de clé API dans le jeu.
- Sauvegarde de secours avant migration.
- Test de corruption et de concurrence.

## Pyramide de tests

| Niveau | Outil prévu | Ce qui est testé | Statut outil |
|---|---|---|---|
| Unitaire | TestEZ ou Jest-Lua | Modules purs, calculs, validation | À installer |
| Intégration | Studio, 2 clients | Remotes, état serveur, sauvegarde | Manuel possible |
| Sécurité | Client de test + scripts | Spam, payload invalide, permissions | À construire |
| Régression | Suite automatisée | Fonctions déjà validées | À construire |
| Performance | MicroProfiler | Frame time, mémoire, réseau | Studio |
| Playtest | Humain | Compréhension, plaisir, friction | Manuel |

## CI gratuite prévue

À chaque push (une fois le dépôt créé) :

1. formatage (`stylua --check`) ;
2. lint (`selene`) ;
3. analyse de types (`luau-analyze` ou LSP) ;
4. tests unitaires ;
5. build Rojo ;
6. archivage des logs comme preuves.

Aucun workflow ne doit publier automatiquement sur Roblox.

## Budgets de performance (hypothèses à mesurer)

| Métrique | Cible initiale | Statut |
|---|---|---|
| Temps serveur par frame | < 4 ms | Hypothèse |
| Pic mémoire serveur | < 1 Go | Hypothèse |
| Taux de remotes | < 20/s par joueur | Hypothèse |
| Temps de chargement | < 15 s sur mobile | Hypothèse |
| Erreurs runtime par session | 0 critique | Cible |

Ces chiffres ne sont pas des mesures.

## Definition of Done

Une tâche de code est terminée si :

- le code compile et passe le lint ;
- les tests pertinents passent ;
- la revue a été faite ;
- les risques de sécurité ont été vérifiés ;
- la preuve (log, capture, sortie) est référencée ;
- la documentation est à jour ;
- aucun secret n'a été introduit.

## Boucles et escalade

- 3 tentatives maximum sur un bug, puis escalade.
- Aucun correctif « au hasard » sans reproduction.
- Un test de régression est ajouté pour chaque bug corrigé.
- Un défaut critique bloque la livraison.

## Prochaines étapes (avec autorisation)

1. Installer la chaîne gratuite et consigner les versions.
2. Créer un projet jouet et vérifier Rojo + Studio.
3. Écrire un module testable et un test unitaire.
4. Configurer la CI.
5. Seulement ensuite, démarrer le prototype du jeu retenu.
