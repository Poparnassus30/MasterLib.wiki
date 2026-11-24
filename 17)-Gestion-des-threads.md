# Gestion des threads

**Statut :** convention d’architecture cible
**Périmètre :** threads créés par MasterLib et threads lancés/supervisés par son Framework
**Référence de l’état du code :** branche `dev`, commit `408f0c8`

## Objectif

MasterLib doit pouvoir connaître les threads qu’il lance, leur état et leur propriétaire. Le registre présenté par Rich doit offrir une vue globale, afin d’identifier les tâches actives, arrêtées, en échec ou relancées.

Cette visibilité concerne les activités maîtrisées par MasterLib. Elle ne vise pas à inventorier les threads internes du système d’exploitation ni ceux de logiciels externes non supervisés.

## Principe retenu : un gestionnaire commun

Le système MasterLib possède **un seul gestionnaire technique de threads**, rattaché à `System`. Il est le point de passage commun pour créer, démarrer, enregistrer, arrêter et attendre les threads suivis par MasterLib.

Le Framework ne réimplémente pas ces fonctions et ne maintient pas un second registre faisant autorité. Il conserve son rôle d’orchestration : il décide quelles tâches ou quels modules lancer, selon quelles règles, et quand demander leur arrêt ou leur redémarrage. Pour les démarrer, il utilise le gestionnaire fourni par le système MasterLib et lui transmet les informations de propriétaire et de relation.

Les décisions d’orchestration restent donc au Framework ; le cycle de vie technique et le registre restent communs.

## Visibilité et responsabilités

| Activité | Responsable de l’orchestration | Gestionnaire technique | Visible dans le registre global |
|---|---|---|---|
| Thread interne au noyau ou au système MasterLib | Composant MasterLib concerné | Gestionnaire de `System` | Oui |
| Exécuteur du Framework, s’il tourne dans un thread dédié | Système MasterLib | Gestionnaire de `System` | Oui |
| Tâche ou worker demandé par le Framework | Framework | Gestionnaire commun fourni par `System` | Oui, avec son propriétaire |
| Thread non lancé ou non supervisé par MasterLib/Framework | Hors périmètre | Aucun | Non |

Le Framework peut demander le lancement de threads pour les modules, mais cela ne crée pas un deuxième mécanisme de gestion. Leurs entrées doivent remonter au même registre, avec des relations permettant de les rattacher au Framework et, le cas échéant, au module concerné.

## Représentation dans le registre Rich

Une entrée représente un thread réel créé ou supervisé par MasterLib. Elle expose au minimum :

- son type (`thread`) et un nom stable ;
- son identifiant de thread, lorsqu’il est disponible ;
- son état observé et son état souhaité ;
- son propriétaire et sa relation parent ;
- ses dates de démarrage et de fin ;
- son compteur de redémarrages, si une politique de redémarrage existe ;
- son erreur associée, le cas échéant.

Exemple de vue attendue :

| Type | Nom | PID / ID | État | Souhaité | Relations |
|---|---|---:|---|---|---|
| thread | framework | identifiant | RUNNING | RUNNING | system |
| thread | framework/module_x/tache_y | identifiant | RUNNING | RUNNING | framework |

Le nom `framework` désigne une ligne de type `thread` uniquement si l’exécuteur du Framework est effectivement lancé dans un thread dédié. Si le Framework s’exécute dans le thread principal du noyau, le registre ne doit pas inventer un thread : il faut représenter le Framework comme un composant/service et enregistrer séparément ses vrais threads.

## Cycle de vie attendu

Toute création suivie passe par le gestionnaire commun. Le registre doit être renseigné avant que le thread puisse effectuer son travail, puis mis à jour au fil de son cycle de vie. Les états observés distinguent au minimum le démarrage, l’exécution, l’arrêt demandé, l’arrêt terminé et l’échec.

Une relance correspond à un nouveau démarrage observable et doit conserver assez d’informations pour repérer une boucle de redémarrages. Une exception de thread doit mettre à jour son état et être associée au système commun de représentation des erreurs.

## État actuel et écarts à traiter

Au commit de référence, le démarrage de `watch_config` passe par `System.thread_manager`. Le thread d’écoute du transport IPC et le `Timer` utilisé pour différer l’arrêt sont démarrés directement. Le Framework contient aussi son propre `ManagerThread`, tandis que son thread de socket est lancé à part.

Ces chemins doivent être raccordés au gestionnaire commun selon la convention ci-dessus. La présente page fixe la cible ; elle ne signifie pas que ces changements sont déjà intégrés.

## Règle de développement

Avant d’ajouter un démarrage de thread dans MasterLib ou dans le Framework, vérifier qu’il utilise le gestionnaire commun et qu’il fournit un nom, un propriétaire et une relation adaptés. Aucun composant ne doit créer son propre gestionnaire ou registre de threads faisant double emploi avec celui de `System`.
