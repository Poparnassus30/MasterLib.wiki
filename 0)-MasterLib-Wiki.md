# Comment lire le Wiki MasterLib

Cette page fixe la règle de lecture : le Wiki est le dictionnaire technique de la version présente dans le dépôt, tandis que le README reste le point d’entrée pour installer et lancer la commande master.

## Périmètre

Chaque page technique indique le commit de la branche dev qu’elle décrit. Si le dépôt évolue, les descriptions de méthodes et les numéros de ligne peuvent changer; le nom du fichier et le commit sont donc les repères fiables. Les pages distinguent explicitement le code existant, les composants raccordés, les éléments non utilisés au démarrage et les propositions futures.

Le Wiki n’affirme pas qu’une architecture prévue est déjà fonctionnelle. Par exemple, la blockchain, le réseau distribué, le serveur web IHM et le chargement fiable des modules restent hors du chemin d’exécution actuellement documenté.

## README, Wiki et code

- README : installation, commande master, options et séquence d’utilisation destinée à l’utilisateur.
- Wiki : arborescence du dépôt, déroulement interne, rôles des classes et méthodes, flux d’état, fichiers produits, intégration réelle et limites.
- Dépôt : référence définitive pour le comportement; le Wiki est une explication vérifiable du code, pas une API parallèle.

## Étiquettes d’état

| Mention | Sens |
|---|---|
| Présent et raccordé | Le chemin normal appelle ce code. |
| Présent mais non raccordé | Le code existe, mais il n’est pas appelé par le démarrage courant. |
| Squelette / documentation | Il n’y a pas encore d’implémentation exploitable. |
| Défaut constaté | Les définitions et appels visibles sont incompatibles ou incomplets. |
| À vérifier | L’usage effectif ou l’impact exige une recherche d’appels ou une exécution contrôlée. |
| Proposition | Choix d’architecture futur; ce n’est pas encore dans le programme. |

## Ordre pour comprendre MasterLib

Commencer par [Architecture générale](https://github.com/Poparnassus30/MasterLib/wiki/1%29-Architecture-g%C3%A9n%C3%A9rale), puis suivre [Démarrage et arrêt](https://github.com/Poparnassus30/MasterLib/wiki/2%29-D%C3%A9marrage-et-arr%C3%AAt), [Registre](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre), [KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC), puis [IHM](https://github.com/Poparnassus30/MasterLib/wiki/5%29-IHM). La [page Home](https://github.com/Poparnassus30/MasterLib/wiki) contient l’index complet.

Pour chaque méthode, lire aussi son appelant : une méthode définie mais jamais appelée n’est pas une fonctionnalité accessible. La page [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique) recense les incohérences et les composants non raccordés; elle ne signifie pas que chaque problème est observé en production.