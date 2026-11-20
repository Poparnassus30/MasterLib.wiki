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

## 5. Vision finale — réseau d’instances ReineRouge

La vision à long terme est de faire fonctionner plusieurs machines comme un réseau coordonné. Chaque machine héberge une instance MasterLib avec son propre noyau local ; l’application ReineRouge utilise ces instances pour répartir ses fonctions métier et ses calculs, notamment ceux de ses différents cortex IA.

Le réseau ne doit pas être un simple accès distant à un serveur unique. Une instance doit conserver son état local et pouvoir gérer proprement les coupures réseau ; les tâches déjà acceptées ne doivent pas disparaître parce que le poste depuis lequel l’utilisateur dialoguait s’éteint ou perd sa connexion.

### 5.1 Rôles maître et esclave

- **Instance maître / coordinatrice :** reçoit ou relaie les demandes autorisées, les transforme en tâches, garde leur état, choisit les instances capables de les traiter et rassemble les résultats.
- **Instances esclaves / exécutantes :** annoncent leurs capacités et ressources disponibles, acceptent des tâches compatibles, les exécutent localement et renvoient leur résultat ainsi que les éléments permettant de contrôler son intégrité.
- **Point d’interaction :** l’utilisateur peut se connecter depuis un appareil ou une instance différente du maître. Le point d’accès transmet sa demande au réseau ; il n’est pas nécessairement la machine qui réalise le calcul.
- **Nœud hors ligne :** quand une instance perd le réseau, ses tâches et changements déjà enregistrés localement doivent rester en attente et être synchronisés à la reconnexion, selon les règles de priorité et de conflit qui restent à définir.

Ces noms décrivent les rôles visés, pas une topologie déjà implémentée. Il reste à choisir si le rôle maître est permanent, élu, redondant ou attribué selon la session. Le réseau devra aussi éviter qu’une panne du maître bloque toutes les tâches.

### 5.2 Répartition du calcul et des cortex

ReineRouge pourrait découper une demande en unités de travail, puis demander à MasterLib de les affecter aux instances selon leurs capacités déclarées : processeur, mémoire, accélérateur éventuel, logiciels disponibles, charge, latence réseau, disponibilité et règles de sécurité.

Une instance peut héberger un ou plusieurs services ou cortex spécialisés. Le planificateur ne doit pas supposer que tous les nœuds savent exécuter toutes les tâches : chaque capacité doit être décrite et versionnée. Les tâches longues doivent avoir un état persistant et des règles de reprise ; les résultats partiels, les délais et les tentatives répétées doivent être gérés explicitement.

La **logique de répartition, d’ordonnancement et de transport** relève de MasterLib ou de ses services génériques. La **décomposition cognitive d’une demande, le choix métier des cortex et l’interprétation de leurs réponses** relèvent de ReineRouge. Cette frontière reste à préciser par des contrats communs.

### 5.3 File de tâches et tolérance aux coupures

Le fonctionnement envisagé est le suivant :

1. Une demande est reçue par ReineRouge et convertie en tâche décrite par un identifiant, un objectif, des contraintes, une priorité et un contexte autorisé.
2. L’instance qui accepte la tâche enregistre d’abord une entrée durable dans sa file locale ; la tâche ne dépend donc pas de la durée de vie du terminal ou du poste utilisateur.
3. Le réseau vérifie l’identité et l’intégrité des données reçues, puis publie ou réplique l’état de la tâche.
4. Le maître attribue le travail à une instance disponible, ou le laisse en attente si aucune capacité n’est joignable.
5. L’instance exécutante renvoie l’état et le résultat. Le demandeur ou le maître contrôle le résultat avant de le marquer comme validé.
6. Les changements importants peuvent être diffusés immédiatement ; une synchronisation périodique réconcilie les états et réduit le risque de perte après une coupure.

Ce parcours est une cible de conception, pas le comportement du code actuel. Il faudra définir les garanties de livraison, les accusés de réception, les doublons, l’idempotence, les conflits, l’expiration, l’annulation, les reprises et la conservation des tâches.

### 5.4 Place envisagée de la blockchain

La blockchain n’est pas censée effectuer elle-même les calculs IA. Sa place éventuelle serait de fournir aux instances un mécanisme partagé de confiance et de traçabilité : identité des nœuds, versions reconnues, annonces ou changements importants du registre distribué, publication de tâches, attribution, transitions d’état et preuves d’intégrité.

Les gros contextes et résultats de calcul resteraient probablement stockés et transmis hors chaîne, dans les espaces de données adaptés ; la chaîne pourrait référencer leurs empreintes cryptographiques et leurs emplacements autorisés. Une empreinte permet de détecter qu’un contenu a changé, mais **ne prouve pas à elle seule que le calcul est correct**, que le résultat est vrai ou que l’émetteur est autorisé. Il faut donc concevoir séparément signatures, permissions, validation métier et éventuelles preuves de calcul.

Le consensus, la gouvernance, la résistance aux nœuds malveillants, la confidentialité, les coûts et les mécanismes de mise à jour ne sont pas définis. La blockchain doit répondre à un besoin concret que le registre local et un journal répliqué ne résolvent pas ; elle ne doit pas être ajoutée simplement parce que le réseau est distribué.

### 5.5 Répartition des responsabilités entre MasterLib et ReineRouge

| Sujet | MasterLib, socle générique | ReineRouge, application métier |
|---|---|---|
| Exécution | Noyau local, services, processus, supervision, cycle de vie des composants. | Choix des fonctions métier à lancer. |
| Réseau | Identité technique des instances, protocoles, files de tâches, transport, accusés de réception et synchronisation. | Définition du travail métier et de son contexte. |
| Calcul | Déclaration des capacités, affectation et suivi d’exécution génériques. | Choix du cortex IA, stratégie cognitive, création ou modification des cortex et interprétation des résultats. |
| État | Registre opérationnel local et mécanismes de réplication éventuellement retenus. | Données et états propres à l’application. |
| Interface | Données communes de supervision et commandes génériques autorisées. | Menus et pages métier de ReineRouge, dans le cadre des contrats et permissions. |
| Blockchain éventuelle | Couche générique d’identité, consensus et preuves, si sa nécessité est établie. | Règles métier qui déterminent quelles opérations ReineRouge souhaite publier ou valider. |

## 6. Ce qui est actuel, visé et encore ouvert

| Élément | État au commit documenté | Cible ou question ouverte |
|---|---|---|
| Noyau et lancement | Noyau local lancé en arrière-plan ; le cycle de base a été observé manuellement. | Fiabiliser tous les chemins et documenter les garanties de démarrage/arrêt. |
| Registre | Registre local utilisé pour afficher l’état des composants ; persistance et portée limitées. | Définir registre métier, historique, persistance et réplication sans confondre ces usages. |
| Bus et transport | KernelBus et IPC local TCP loopback présents dans le chemin de supervision. | Contrats interprocessus puis protocole réseau sécurisé entre instances. |
| Interface | Supervision Rich disponible ; service commun et web non réalisés dans ce commit. | Service de données indépendant, clients console/web facultatifs, puis pages métier. |
| Modules et calcul | Des modules/prototypes existent, mais leur chargement métier n’est pas démontré dans le démarrage normal. | API stable, cycle de vie, déclaration de capacités et ordonnancement de calcul. |
| Plusieurs instances | Aucun réseau distribué opérationnel n’est constaté. | Nœuds maître/esclaves, tolérance aux coupures, files durables et synchronisation. |
| Blockchain | Pas de chaîne opérationnelle constatée dans ce code. | Étudier sa fonction, les données ancrées, le consensus et la gouvernance après définition du réseau. |

## 7. Décisions à prendre avant d’implémenter le réseau

La vision décrit les résultats recherchés ; les choix suivants restent ouverts et ne doivent pas être considérés comme décidés :

- Le maître est-il permanent, redondant, élu par consensus ou lié à l’utilisateur connecté ? Peut-il y en avoir plusieurs selon les tâches ?
- Quelles tâches peuvent être exécutées hors ligne et comment éviter leur double exécution à la reconnexion ?
- Comment attribuer une tâche, mesurer la confiance d’un résultat et traiter un nœud qui renvoie un résultat invalide ?
- Quelles données peuvent quitter une instance, et lesquelles doivent rester locales ou chiffrées de bout en bout ?
- Le registre distribué contient-il l’état courant, des événements signés, ou seulement des empreintes et preuves ?
- Quelles opérations nécessitent un consensus ? La blockchain est-elle préférable à un journal append-only répliqué pour ces opérations ?
- Comment sont gérés versions incompatibles, révocation d’un nœud, mise à jour logicielle et retour arrière ?
- Quels critères mesurables détermineront qu’une instance est éligible : ressources, charge, latence, sécurité, version ou spécialisation ?

## 8. Comment utiliser cette feuille de route

Pour chaque évolution, mettre à jour trois éléments distincts :

1. **Objectif** : le besoin et le résultat attendu.
2. **Conception** : les contrats, responsabilités et échanges retenus.
3. **État du code** : fichiers présents, fonctions réellement raccordées et vérifications effectuées.

Quand une étape avance, actualiser cette page et les pages techniques concernées. Garder la page de diagnostic associée à son commit comme historique, sans la réécrire pour prétendre que le code futur était déjà présent.
