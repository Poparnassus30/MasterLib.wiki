# MasterLib — documentation du code

Ce Wiki décrit **l’état réellement présent dans le dépôt**, pas seulement l’architecture visée. Les pages indiquent la branche et le commit examinés; les propositions et les composants incomplets sont signalés comme tels.

MasterLib fournit aujourd’hui un noyau local lançable avec la commande master, un registre en mémoire avec sauvegarde locale, un KernelBus et un transport IPC TCP loopback, ainsi qu’un moniteur console Rich. Les modules métier ne sont pas encore chargés par le démarrage normal. Le serveur web IHM et le service de données partagé sont une étape de conception, pas des composants actuellement opérationnels.

## Parcours conseillé

1. [Architecture générale](https://github.com/Poparnassus30/MasterLib/wiki/1%29-Architecture-g%C3%A9n%C3%A9rale) — couches, arborescence actuelle et distinctions entre code livré et feuille de route.
2. [Démarrage et arrêt](https://github.com/Poparnassus30/MasterLib/wiki/2%29-D%C3%A9marrage-et-arr%C3%AAt) — parcours réel de la commande master jusqu’au noyau.
3. [Registre](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre) — objets suivis, états, sauvegarde et limites.
4. [KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC) — échanges entre le client de supervision et le noyau.
5. [IHM](https://github.com/Poparnassus30/MasterLib/wiki/5%29-IHM) — fonctionnement actuel de Rich et conception indépendante prévue pour la console et le web.
6. [Gestion des erreurs](https://github.com/Poparnassus30/MasterLib/wiki/16%29-Gestion-des-erreurs) — format commun proposé, espaces de codes et passage progressif des logs libres aux erreurs structurées.

## Référence par sujet

| Sujet | Page |
|---|---|
| Résolution des chemins, runtime, PID, endpoint, logs et tree_project.txt | [Chemins et fichiers de données](https://github.com/Poparnassus30/MasterLib/wiki/6%29-Chemins-et-fichiers-de-donn%C3%A9es) |
| Commandes master, options et diagnostic local | [Commandes et diagnostic](https://github.com/Poparnassus30/MasterLib/wiki/7%29-Commandes-et-diagnostic) |
| Scanner, modules présents et contrat d’extension | [Modules et extensions](https://github.com/Poparnassus30/MasterLib/wiki/8%29-Modules-et-extensions) |
| Bugs observés, fonctions non raccordées, dettes et priorités | [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique) |
| Classes de service et framework historique | [Services et framework historique](https://github.com/Poparnassus30/MasterLib/wiki/10%29-Services-et-framework-historique) |
| Configuration, système, sous-processus et threads | [Système, configuration et gestionnaires](https://github.com/Poparnassus30/MasterLib/wiki/11%29-Syst%C3%A8me,-configuration-et-gestionnaires) |
| Paquet MasterStruct et contrats de données réellement définis | [MasterStruct et contrats de données](https://github.com/Poparnassus30/MasterLib/wiki/12%29-MasterStruct-et-contrats-de-donn%C3%A9es) |
| Rôle et comportement des méthodes dans les modules applicatifs actuels | [Dictionnaire des modules applicatifs](https://github.com/Poparnassus30/MasterLib/wiki/13%29-Dictionnaire-des-modules-applicatifs) |
| Proposition de contrat commun d’erreurs et état de son adoption | [Gestion des erreurs](https://github.com/Poparnassus30/MasterLib/wiki/16%29-Gestion-des-erreurs) |

## Diagnostic versionné

[Diagnostic du commit 4fac4f0](https://github.com/Poparnassus30/MasterLib/wiki/14%29-Diagnostic-du-commit-4fac4f0) — constats manuels du démarrage, diagnostic du message rouge après l’arrêt et défauts statiques repérés dans cette version.

## Objectifs et vision finale

[Objectifs et feuille de route](https://github.com/Poparnassus30/MasterLib/wiki/15%29-Objectifs-et-feuille-de-route) — finalité de MasterLib, séparation avec ReineRouge, vision du réseau maître/esclaves, calcul distribué, files de tâches et place envisagée de la blockchain. Cette page distingue explicitement la vision du code actuel.

## Méthode de lecture

- **Présent et raccordé** : le chemin normal de MasterKernel l’utilise.
- **Présent mais non raccordé** : du code existe, mais le démarrage actuel ne l’appelle pas.
- **Squelette ou documentation** : l’intention est décrite, mais il n’existe pas d’implémentation utilisable.
- **Défaut probable** : les appels et définitions du dépôt montrent une incohérence; la page d’audit en explique l’effet attendu.

La page [0) MasterLib Wiki](https://github.com/Poparnassus30/MasterLib/wiki/0%29-MasterLib-Wiki) présente la façon de lire cette documentation. Le [README du dépôt](https://github.com/Poparnassus30/MasterLib/blob/dev/readme.md) reste le guide d’utilisation et de lancement; ce Wiki détaille l’architecture et le code.

Dernier état inspecté : branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.
