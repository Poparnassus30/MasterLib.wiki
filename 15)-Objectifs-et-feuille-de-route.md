# Pourquoi MasterLib existe

> **Statut de cette page :** elle décrit la finalité visée et la feuille de route, pas des fonctions déjà disponibles. Pour l’état réel de la version examinée, consulter [l’architecture](https://github.com/Poparnassus30/MasterLib/wiki/1%29-Architecture-g%C3%A9n%C3%A9rale), [le diagnostic du commit](https://github.com/Poparnassus30/MasterLib/wiki/14%29-Diagnostic-du-commit-4fac4f0) et le code source.

## 1. Finalité

MasterLib a vocation à être le **socle logiciel commun** qui permet de construire et d’exécuter des applications modulaires. Il doit fournir les mécanismes techniques partagés — démarrage du noyau, état de l’instance, registre, échanges entre composants, cycle de vie des modules et services communs — afin que chaque application puisse se concentrer sur son métier.

Dans cette organisation, **MasterLib fournit le cadre et les capacités communes** ; **ReineRouge est une application qui les utilise** pour piloter ses fonctions métier, ses outils et, à terme, ses composants d’intelligence artificielle. Les interfaces de supervision affichent l’état du système ; elles ne doivent pas devenir le lieu où réside la logique du noyau ou de l’application.

## 2. Responsabilités visées

| Responsabilité | Ce que MasterLib devrait fournir | Ce qui reste propre à l’application |
|---|---|---|
| Instance et noyau | Initialisation, configuration, état, arrêt propre et supervision d’une instance. | Le nom, la configuration et les objectifs métier de l’application. |
| Registre | État courant structuré des composants connus : identité, type, état désiré et observé, relations et erreurs utiles. | Les données métier que l’application choisit d’enregistrer et leur interprétation. |
| Communication | Bus interne et contrats d’échange stables entre noyau, services et modules. | Les messages métier et les règles d’utilisation propres à chaque application. |
| Transport | Acheminement local entre processus, puis évolution éventuelle vers des échanges entre instances. | Les décisions métier qui déclenchent l’envoi ou le traitement d’une tâche. |
| Modules et services | Découverte, validation, activation, suivi et arrêt selon un cycle de vie défini. | Les fonctions spécialisées : connecteurs, capteurs, IA, outils et traitements. |
| Interfaces de supervision | Une source de données partagée et indépendante des présentations console ou web. | La présentation et les commandes de l’application, selon les droits et contrats prévus. |

Cette séparation est une **direction d’architecture**. Elle ne signifie pas que toutes ces responsabilités sont déjà implémentées dans le dépôt.

## 3. Principes de conception

1. **Le noyau doit fonctionner sans interface graphique.** Rich et l’interface web sont des clients facultatifs de supervision ; l’absence ou l’arrêt de l’un ne doit pas arrêter le noyau.
2. **Les interfaces lisent un état commun.** Les clients ne doivent pas réimplémenter chacun leur collecte. Un service IHM partagé doit exposer une représentation cohérente des informations autorisées par le noyau et le registre.
3. **Le registre décrit l’état opérationnel courant, pas toute la vérité métier.** Les journaux décrivent les événements, la configuration décrit les paramètres, et les modules possèdent leurs données métier. Il faut éviter de faire du fichier JSON local une autorité universelle.
4. **Les contrats précèdent le branchement des modules.** Identité, états, messages, erreurs, relations, droits et cycle de vie doivent être explicites avant d’élargir le chargement dynamique.
5. **Les frontières locales et distribuées restent distinctes.** Un transport loopback entre processus n’est pas encore un réseau de nœuds ; une blockchain future ne devient pas automatiquement la source d’autorité du registre local.
6. **Une capacité annoncée doit être raccordée et vérifiable.** Un fichier présent, un prototype ou une classe historique ne suffit pas à dire qu’une fonction est utilisable.

## 4. Feuille de route proposée

Les étapes ci-dessous donnent un ordre de travail. Elles sont à confirmer au fur et à mesure de la conception ; elles ne constituent pas une promesse de livraison datée.

### Étape A — Stabiliser le socle local

- Fiabiliser les commandes de démarrage, état, supervision et arrêt.
- Définir clairement le registre en mémoire et sa persistance locale : données conservées, fréquence d’écriture, reprise après arrêt et comportement en cas de corruption.
- Stabiliser les contrats du KernelBus et du transport IPC local.
- Distinguer dans les interfaces noyau arrêté, transport indisponible et erreur réelle.
- Documenter les responsabilités des gestionnaires et supprimer ou réparer les chemins non raccordés avant de les utiliser.

**État au commit documenté :** démarrage, statut, affichage Rich, arrêt propre et redémarrage ont été observés manuellement. Cette observation ne valide pas tous les gestionnaires ni les modules ; voir le [diagnostic versionné](https://github.com/Poparnassus30/MasterLib/wiki/14%29-Diagnostic-du-commit-4fac4f0).

### Étape B — Définir l’API des modules

- Fixer un contrat importable et versionné pour les modules.
- Définir leur découverte, validation des métadonnées, dépendances et configuration.
- Définir les états et transitions du cycle de vie : détecté, prêt, actif, arrêté, en erreur, et les transitions réellement nécessaires.
- Établir comment un module s’enregistre dans le registre, publie ses capacités et échange via le bus.
- Raccorder progressivement un module pilote et vérifier son cycle complet avant généralisation.

### Étape C — Construire les interfaces indépendantes

- Créer un service IHM qui collecte et structure une seule fois les données utiles issues du système MasterLib.
- Faire de Rich un client de ce service, responsable du formatage console.
- Créer séparément le serveur web et son client navigateur ; ne pas dépendre du lancement de Rich.
- Définir les commandes autorisées, l’authentification et les limites d’accès avant de permettre à l’interface web de modifier le système.
- Ajouter les pages métier de ReineRouge comme fonctions de l’application, au-dessus des services communs et selon des contrats définis.

**État au commit documenté :** Rich existe dans le parcours de supervision ; le serveur web et le service de données partagé sont encore à construire.

### Étape D — Développer les services et applications

- Ajouter des services réutilisables avec des interfaces stables et des dépendances explicites.
- Développer les modules spécialisés dans leurs dépôts ou espaces prévus, sans faire dépendre le noyau de détails propres à un matériel ou à un fournisseur.
- Laisser ReineRouge composer ces capacités et conserver sa logique métier au niveau de l’application.
- Mesurer les ressources, la fiabilité, les journaux et la reprise de chaque composant avant d’augmenter la charge.

### Étape E — Étudier le fonctionnement multi-instance

- Définir l’identité, la découverte, l’authentification et les relations entre instances.
- Établir un protocole réseau sécurisé et la gestion des pertes de connexion, doublons, retards et reprises.
- Déterminer ce qui reste local à chaque registre et quelles informations peuvent être répliquées.
- Étudier ensuite la blockchain ou un journal distribué : son rôle, les données qu’il valide, les mécanismes de consensus, les coûts et les scénarios de panne.

**État au commit documenté :** le transport constaté est local ; le réseau distribué et la blockchain sont des objectifs de conception, pas des capacités opérationnelles.

## 5. Ce qui n’est pas encore décidé

La vision doit rester assez précise pour guider le code sans transformer des hypothèses en décisions déjà prises. Plusieurs sujets nécessitent une conception avant implémentation :

- Le contrat exact d’un module et sa compatibilité entre versions de MasterLib.
- Le format durable du registre et sa frontière avec la configuration, les journaux et les données métier.
- Les droits permettant à une interface ou à un module de lire ou modifier l’état.
- Le protocole et le modèle de sécurité des communications entre machines.
- Le rôle exact d’une blockchain éventuelle et la manière dont elle coexisterait avec l’état opérationnel local.
- Le mécanisme d’installation, mise à jour, isolation et retour arrière des modules.

## 6. Comment utiliser cette feuille de route

Pour chaque évolution, mettre à jour trois éléments distincts :

1. **Objectif** : le besoin et le résultat attendu.
2. **Conception** : les contrats, responsabilités et échanges retenus.
3. **État du code** : fichiers présents, fonctions réellement raccordées et vérifications effectuées.

Quand une étape avance, actualiser cette page et les pages techniques concernées. Garder la page de diagnostic associée à son commit comme historique, sans la réécrire pour prétendre que le code futur était déjà présent.
