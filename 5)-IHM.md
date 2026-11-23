# IHM — interface de supervision

> **État observé le 23 novembre 2026 — branche `dev`.** La première intégration de `ServiceIhm` et du contrat d’erreur commun est en place. Après correction du callback de statut, le moniteur Rich affiche le noyau `RUNNING`, le transport IPC et le registre local sans nouvelle erreur dans le journal. L’IHM web et l’espace d’exécution des interfaces de modules ne sont pas encore implémentés.

Cette page distingue les composants déjà essayés des choix d’architecture qui restent à construire. La validation décrite ici est un essai manuel de démarrage et de supervision; elle ne signifie pas que toutes les fonctions de l’IHM sont terminées.

## Principe de fonctionnement actuel

Le noyau peut tourner sans interface. Le moniteur Rich est lancé séparément par `master monitor` et communique avec le noyau par le transport IPC local. Il ne démarre pas le noyau et `Ctrl+C` arrête le moniteur, pas le noyau.

~~~text
masterkernel (processus de fond)
   ├─ registre en mémoire
   ├─ KernelBus + handlers de supervision
   ├─ ServiceIhm (snapshot de supervision)
   └─ TransportIpc TCP loopback
          ↑ requêtes/réponses locales
     KernelIhm (commande master monitor)
          └─ rendu Rich dans le terminal
~~~

Le transport IPC est une communication locale utilisant le contrat de messages MasterLib; ce n’est pas HTTP. Le navigateur ne peut pas s’y connecter directement.

## Première intégration de ServiceIhm

`src/masterservice/service/ihm/service_ihm.py` fournit le point commun de préparation du snapshot de supervision. L’intégration expose le snapshot au noyau et au client Rich via le contrat/topic `ihm.snapshot`; les données comprennent notamment l’état du noyau et les entrées du registre. La console reste chargée de présenter les données, pas de définir leur format.

La gestion des erreurs s’appuie sur le contrat partagé dans `masterstruct` et sur les composants d’erreur de `masterservice`. Une erreur d’obtention du snapshot peut ainsi être convertie en réponse structurée avec code et identifiant, puis journalisée, au lieu d’être seulement affichée comme une exception brute.

Lors du premier essai, le fournisseur de statut appelait `Kernel._handle_status` sans son argument message obligatoire. Le callback a été corrigé pour lui fournir le message attendu. Après cette correction, le moniteur Rich a affiché `RUNNING`, le transport `ipc.tcp_loopback` et le registre local; les journaux fournis ensuite ne montrent plus la répétition de `SNAPSHOT_UNAVAILABLE`.

> Cette intégration est un premier jalon fonctionnel. Elle ne crée pas encore un serveur web, un processus de supervision autonome ou un contrat complet pour toutes les catégories d’erreur futures.

## Moniteur Rich aujourd’hui

La commande `master monitor ...` lance le client de supervision dans le processus du terminal courant. Celui-ci affiche le statut du noyau et les éléments connus du registre. Le moniteur et le noyau ont donc des cycles de vie distincts.

Le tableau Rich est une vue de supervision MasterLib. Il montre les composants effectivement inscrits au registre (par exemple `system`, `kernel`, `config`, `transport` et les threads connus). Un service ne peut apparaître comme actif que s’il est effectivement démarré et publié dans ce registre. La présence de `ServiceIhm` dans le code ne signifie pas qu’un serveur web ou une interface navigateur tourne.

## IHM web — pas encore implémentée

`src/masterkernel/kernel/kernel_ihm_web.py` reste un squelette/commentaire. Aucun serveur HTTP, route, API JSON ou WebSocket de supervision n’est disponible à ce stade.

Pour qu’un navigateur affiche la supervision, il faudra un composant serveur HTTP(S). Une classe Python peut contenir la logique de ce serveur, mais le serveur est le processus qui écoute sur une adresse et un port et répond en HTTP. Le navigateur ne parlera pas directement au transport IPC du noyau.

Le flux envisagé est : navigateur → serveur web MasterLib → couche de supervision/KernelBus → snapshot et réponses vers le navigateur. Le serveur web utilisera les contrats publics de MasterLib; il n’accédera pas directement aux objets internes du noyau. Un premier déploiement local pourra écouter uniquement sur `127.0.0.1`; l’exposition à d’autres machines nécessitera une décision explicite sur l’authentification et le réseau.

## Trois espaces à distinguer

Ces espaces décrivent des responsabilités et des vues logiques. Ils ne nécessitent pas trois serveurs physiques ni trois processus dès le départ.

| Espace | Responsabilité | Contenu envisagé |
|---|---|---|
| **Administration MasterLib** | Superviser et administrer le runtime MasterLib. | État du noyau, transport, services, threads, registre, configuration, erreurs; inventaire, état et cycle de vie des modules MasterLib. C’est l’évolution web possible du moniteur Rich. |
| **IHM métier ReineRouge** | Présenter les fonctions propres au logiciel métier. | Réseau ReineRouge, règles métier, données métier et actions autorisées selon l’identité et les permissions. MasterLib fournit des capacités; ReineRouge décide comment les exploiter. |
| **Espace d’utilisation des modules** | Permettre à l’utilisateur d’exploiter une fonction de module. | Une vue ou un écran interactif, par exemple une calculatrice avec des boutons. Le module fournit une capacité; l’application hôte orchestre son exécution et choisit comment présenter son interface. Tous les modules n’ont pas nécessairement une interface graphique. |

L’inventaire et le cycle de vie des modules appartiennent à l’administration MasterLib. L’écran où l’utilisateur se sert d’un module appartient à l’application qui l’exploite, ou à un espace applicatif qu’elle héberge. Ce sont deux besoins différents.

Pour une première version web, un seul processus Python pourrait servir plusieurs espaces séparés par des routes ou des vues (par exemple `/masterlib`, `/app` et `/modules`). On pourra séparer les processus plus tard si l’isolation, les permissions, la charge ou le cycle de vie le justifient. Le découpage des vues ne doit pas mélanger les responsabilités ni donner aux modules un accès arbitraire au noyau.

## Modèle de données à préserver

Le registre en mémoire est la source de l’état courant. Le fichier JSON du registre est une copie persistée sur disque; il ne représente pas à lui seul le flux vivant de supervision.

Le snapshot commun devra évoluer vers des objets de lecture stables (état du noyau, entrées du registre, relations, modules, erreurs et horodatage). La console Rich et les futurs clients web pourront afficher ces données différemment. Les futures commandes de contrôle devront emprunter des topics explicites du bus/IPC et appliquer des validations et permissions; une route HTTP ne devra pas modifier directement les objets internes.

## Séparation des responsabilités

- **MasterLib** fournit le runtime, le KernelBus, les transports, le registre, les services techniques et les contrats de modules.
- **Administration MasterLib** observe et administre ces ressources techniques; Rich est aujourd’hui l’adaptateur disponible.
- **ReineRouge** est l’application métier qui utilise MasterLib et décide de ses écrans et opérations métier.
- **Les interfaces de modules** servent à exploiter une capacité de module dans son contexte applicatif; elles ne remplacent pas l’inventaire et la gestion des modules côté MasterLib.

## Étapes restantes

1. Consolider le contrat du snapshot et le modèle commun d’erreur au fil des intégrations.
2. Définir le serveur HTTP local et son adaptateur de présentation pour l’administration MasterLib.
3. Définir l’authentification, les permissions et les opérations de contrôle avant toute exposition réseau.
4. Concevoir séparément l’IHM métier ReineRouge et la façon dont elle intègre les interfaces de modules.

[Registre local](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre) · [KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC) · [Démarrage et arrêt](https://github.com/Poparnassus30/MasterLib/wiki/2%29-D%C3%A9marrage-et-arr%C3%AAt) · [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique)
