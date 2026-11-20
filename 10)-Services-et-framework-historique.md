# Services et framework historique

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Ce chapitre décrit `src/masterservice`. Malgré son nom, le dossier contient à la fois une petite API abstraite, un framework historique de modules et plusieurs fichiers vides/squelettiques. Il ne constitue pas encore un ensemble de services tous raccordés à MasterKernel.

## API de service : `framework/serviceApi.py`

`ServiceApi` est une classe abstraite destinée à standardiser les services.

| Méthode | Rôle |
|---|---|
| `__init__(...)` | Initialise l’identité et les éléments de base du service. |
| `get_identity()` | Retourne les informations d’identité déclarées. |
| `get_capabilities()` | Méthode abstraite : chaque service concret doit annoncer ses capacités. |
| `get_health()` | Méthode abstraite : doit exposer un état de santé. |
| `get_handlers()` | Méthode abstraite : fournit les handlers de requêtes du service. |
| `dispatch_request(request)` | Cherche le handler correspondant au topic de la requête et le déclenche; renvoie l’erreur prévue si aucun handler n’est défini. |

Cette API n’est pas enregistrée dans le KernelBus du chemin noyau actuel. Les méthodes abstraites expriment une interface à implémenter, mais l’existence de cette classe ne signifie pas que des services la respectent.

## Framework historique : `framework/FrameServices.py`

Ce fichier contient une seconde architecture d’exécution, distincte de `masterkernel.system`.

### Classes et méthodes

| Classe / méthode | Fonctionnement |
|---|---|
| `ManagerThread.lancer_thread(...)` | Enveloppe une fonction cible dans un thread puis le démarre et le suit dans son registre interne. |
| `ManagerThread.stop_all()` | Vide le suivi interne; ne demande pas réellement aux threads d’arrêter leur fonction cible. |
| `ManagerConfig(...)` | Lit la configuration du module, crée une configuration minimale si nécessaire et conserve les valeurs parsées. |
| `ManagerConfig.get(section, key, fallback=...)` | Lit une option du fichier de configuration. |
| `ManagerConfig.set(...)` | Modifie une valeur en mémoire. |
| `ManagerConfig.save()` | Réécrit la configuration sur disque. |
| `ManagerSocket(...)` | Prépare un socket Unix historique sous `/tmp/masterapp_<nom>.sock`. |
| `ManagerSocket.run()` | Attend des requêtes textuelles de supervision comme statut, PID ou arrêt, puis répond avec le protocole historique. |
| `ManagerSocket.arreter_socket()` | Ferme le socket et supprime son fichier quand il existe. |
| `ModuleSystem(...)` | Agrège les mixins de configuration, thread et socket et prépare le système du module. |
| `ModuleSystem.setup_logger()` | Configure le journal du module. |
| `ModuleSystem.initialiser()` | Prépare les composants de l’instance module. |
| `ModuleNoyau(...)` | Point d’entrée du noyau d’un module historique; initialise le système puis démarre sa boucle de travail. |
| `ModuleNoyau.run()` | Exécute une boucle périodique; cette boucle n’est pas le `MasterKernel` actuel. |
| `ModuleNoyau.stop()` / nettoyage | Tente de libérer threads et socket lors de l’arrêt. |

Les détails exacts de cycle et de classes doivent rester rattachés à ce fichier legacy : ces méthodes ne sont pas les gestionnaires utilisés par l’actuel `MasterKernel.run()`.

## Écart avec le transport et le noyau actuels

- L’ancien framework utilise des sockets Unix et des commandes textuelles dans `/tmp/masterapp_*.sock`.
- Le noyau actuel utilise `TransportIpc`, un endpoint JSON sur TCP loopback avec jeton.
- Les gestionnaires de threads et de configuration existent aussi dans `masterkernel.system`; les deux variantes n’ont pas les mêmes signatures ni le même registre.
- Le framework ne participe pas au démarrage documenté par `master start`.
- La méthode `stop_all` du framework historique ne garantit pas l’arrêt effectif des tâches; vider un dictionnaire n’interrompt pas un thread Python.

Ne pas utiliser une classe issue de `FrameServices.py` en supposant qu’elle est interchangeable avec `ManagerThread`, `ManagerConfig` ou `ManagerSubprocess` de la couche système actuelle.

## Autres dossiers du service

| Chemin | État actuel / intention |
|---|---|
| `network/network_dht.py` | Fichier vide; DHT non implémentée. |
| `network/network_lan.py` | Fichier vide; découverte/communication LAN non implémentée. |
| `network/network_protocol.py` | Fichier vide; aucun protocole réseau opérationnel. |
| `node/noeud_manager.py` | Fichier vide; aucun gestionnaire de nœuds actif. |
| `storage/storage_blockchaine.py` | Fichier vide; pas de blockchain ni de stockage distribué. |
| `service/security/service_nmap.py` | Prototype/squelette d’outil de sécurité, pas un service de noyau actif. |
| `service/vision/image_analasyseur.py` | Prototype/squelette de vision; aucun pipeline actif par le noyau. |
| `tools/control_dep.py` | Outil de contrôle des dépendances; distinct du démarrage normal et à examiner avant tout appel automatique. |
| `transport/transport_base` | Dossier sans module Python de base exploitable à ce stade. |
| `transport/ipc/transport_ipc.py` | Transport réellement employé par le noyau; décrit en détail dans KernelBus et transport IPC. |

## Décision d’architecture à prendre

Avant d’ajouter un nouveau `ServiceIhm`, il faudra décider si le dossier `framework` est un ancien prototype à geler/retirer ou une base à adapter. Le service IHM souhaité doit parler les interfaces actuelles du noyau, partager l’accès aux données entre adaptateurs, et ne pas importer Rich. Le créer sans clarifier le framework ajouterait une troisième convention de service à maintenir.

[KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC) · [IHM](https://github.com/Poparnassus30/MasterLib/wiki/5%29-IHM) · [Modules et extensions](https://github.com/Poparnassus30/MasterLib/wiki/8%29-Modules-et-extensions) · [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique)
