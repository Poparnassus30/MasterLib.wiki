# IHM — interface de supervision

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Cette page sépare l’existant de la conception discutée. Rich fonctionne; l’IHM web et le service de données partagé ne sont pas implémentés.

## Principe de fonctionnement actuel

Le noyau peut tourner sans interface. L’IHM est un client extérieur : elle ne démarre pas le noyau et n’est pas nécessaire au bus, au registre ou au cycle de vie. Le moniteur Rich communique avec le noyau par le transport IPC local et affiche ses réponses.

~~~text
masterkernel (processus de fond)
   ├─ registre en mémoire
   ├─ KernelBus + handlers de supervision
   └─ TransportIpc TCP loopback
          ↑ requêtes/réponses
     KernelIhm (commande master monitor)
          └─ rendu Rich dans le terminal
~~~

## Rich aujourd’hui — `src/masterkernel/kernel/kernel_ihm.py`

La classe `KernelIhm` est le client de supervision terminal.

| Méthode | Fonctionnement |
|---|---|
| `__init__(paths, ...)` | Reçoit les chemins et paramètres de connexion nécessaires au client local. |
| `_snapshot()` | Effectue deux requêtes IPC : une pour `kernel.status`, une pour `registry.snapshot`. Les réponses sont demandées l’une après l’autre, donc elles ne sont pas un snapshot transactionnel unique. |
| `generer_affichage(...)` | Transforme les données de statut et les lignes du registre en panneau et tableau Rich. Si la connexion échoue, construit un panneau d’erreur rouge au lieu de faire tomber le noyau. |
| `run(refresh_seconds=1, once=False)` | En mode `once`, affiche une seule lecture. Sinon, rafraîchit l’écran périodiquement. `Ctrl+C` termine le moniteur uniquement; il ne demande pas l’arrêt du noyau. |

La commande `master monitor ...` lance ce client dans le processus du terminal courant. Elle n’installe pas un thread IHM dans le noyau.

## Architecture souhaitée, pas encore codée

Le plan discuté est de ne pas faire dépendre le web de Rich et de ne pas dupliquer l’accès aux données :

1. Ajouter un service de supervision indépendant, envisagé sous `src/masterservice/service/ihm/service_ihm.py`.
2. Faire de ce service un point commun de lecture des états du noyau et du registre via les contrats disponibles (bus/IPC), sans importer de code de rendu Rich.
3. Garder un adaptateur console, envisagé comme `kernel_ihm_console.py`, responsable uniquement de la présentation terminal.
4. Construire un adaptateur web séparé, avec son serveur local et ses vues. Il ne doit pas nécessiter le lancement de Rich.
5. Garder la séparation entre supervision MasterLib et interface métier ReineRouge : MasterLib publie les informations système et des capacités d’extension; l’application métier décidera de ses écrans et actions.

À la date de référence, **aucune classe ServiceIhm, aucun `kernel_ihm_console.py` renommé, aucun serveur web/sockets de supervision n’est présent**. Le plan ne décrit pas une implémentation existante.

## IHM web — état réel

`src/masterkernel/kernel/kernel_ihm_web.py` ne contient qu’un squelette/commentaire. Il n’expose ni route HTTP, ni API JSON, ni WebSocket, ni serveur. Il n’y a donc pas de commande web utilisable et aucune page navigateur ne peut encore afficher le registre.

## Modèle de données à préserver

L’interface Rich affiche des réponses du noyau qui s’appuient sur le registre en mémoire. Elle ne lit pas directement le fichier JSON de sauvegarde. Le fichier JSON du registre est produit lors de la persistance, notamment à l’arrêt propre; il représente une copie locale sur disque, pas le flux vivant du moniteur.

Pour que la future console et le futur web restent cohérents, le service partagé devra fournir des objets de lecture stables (état noyau, entrées de registre, relations, erreurs, horodatage). Les adaptateurs pourront ensuite présenter les mêmes données différemment. Les futures commandes de contrôle devront emprunter le bus/IPC avec des topics et des validations explicites; ne pas transformer les routes web en accès direct arbitraire aux objets internes.

## Distinguer supervision et métier

- **Supervision MasterLib** : démarrage, disponibilité, santé du noyau, transport, services, threads, modules et registre.
- **Fonction métier ReineRouge** : écrans et opérations propres à l’application, ses modules et plus tard ses cortex IA.
- **Lien entre les deux** : une interface applicative peut s’appuyer sur les données et contrats publiés par MasterLib, mais MasterLib ne doit pas imposer l’exécution de Rich pour servir le web.

Les notions de « service commun », « console/web adaptateurs », « navigation par menu » et « page métier » sont une feuille de route. Elles restent à concevoir et à implémenter.

[Registre local](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre) · [KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC) · [Démarrage et arrêt](https://github.com/Poparnassus30/MasterLib/wiki/2%29-D%C3%A9marrage-et-arr%C3%AAt) · [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique)
