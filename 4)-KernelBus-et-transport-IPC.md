# KernelBus et transport IPC

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Fichiers concernés : `src/masterkernel/kernel/kernel_bus.py` et `src/masterservice/transport/ipc/transport_ipc.py`.

## Deux couches différentes

Le **KernelBus** est l’aiguillage interne du noyau : il normalise une enveloppe, cherche un handler par topic et lui transmet l’événement. Le **transport IPC** ouvre un point d’accès local pour que des processus séparés puissent envoyer une requête au noyau. Le client Rich passe par ce transport. Le bus n’est donc pas un réseau distribué : le transport livré est un échange TCP sur l’interface de loopback.

## Enveloppe de message

Le bus transforme les messages en dictionnaire de forme générale :

~~~json
{
  "type": "request",
  "topic": "kernel.status",
  "source": "client",
  "id": "identifiant",
  "ts": 0.0,
  "data": {}
}
~~~

Les valeurs absentes reçoivent des défauts dans `_normalize`. À ce stade, il n’y a pas de validation par schéma, version de protocole, taille de champ ou contrat de topic dans le bus. Le transport ajoute, lui, son jeton d’authentification dans l’enveloppe IPC.

## KernelBus : méthodes

| Méthode | Fonctionnement |
|---|---|
| `__init__(logger=None)` | Initialise le dictionnaire de handlers, les transports enregistrés et l’état de démarrage. |
| `register_handler(topic, handler)` | Associe un topic à une fonction locale appelée lors de la réception. |
| `register_transport(transport)` | Enregistre un transport avant le démarrage. Le code refuse l’enregistrement après que le bus est lancé. |
| `start()` | Démarre les transports enregistrés, qui doivent fournir une méthode `handle`. En cas d’échec, arrête ceux déjà démarrés puis propage l’erreur. |
| `stop()` | Arrête les transports et remet le bus dans son état arrêté. |
| `publish(topic, data=None, source=...)` | Construit un événement avec identifiant UUID et date, puis l’aiguille localement via `handle`. Le nom `publish` ne signifie pas encore diffusion à plusieurs processus ou nœuds. |
| `handle(message)` | Contrôle que l’entrée est un dictionnaire, normalise les champs, sélectionne le handler selon `topic`, puis renvoie sa réponse dans l’enveloppe de résultat. Les exceptions de handler sont capturées et deviennent des erreurs de réponse. |
| `_normalize(message)` | Complète les champs manquants et fixe une forme commune minimale. Ce n’est pas un validateur de schéma. |

Au démarrage courant, le noyau enregistre notamment les topics `kernel.ping`, `kernel.status`, `registry.snapshot` et `kernel.shutdown`. Cette liste est la surface actuellement visible via le bus, pas un protocole complet pour les modules.

## TransportIpc : fonctionnement concret

Le fichier `transport_ipc.py` expose `TransportIpc`. Il choisit un port TCP libre sur `127.0.0.1`, écrit un endpoint JSON et un jeton aléatoire dans le répertoire socket de l’instance. Le répertoire est protégé avec les permissions utilisateur; le fichier de jeton est créé en mode restrictif. Le serveur attend une ligne JSON, vérifie le jeton avec comparaison en temps constant, transmet le message au bus, puis renvoie une ligne JSON de réponse.

| Méthode | Fonctionnement |
|---|---|
| `__init__(endpoint_path, token_path, handler, ...)` | Prépare le chemin de l’endpoint, du secret et le callback du bus. |
| `start()` | Crée le serveur TCP loopback, génère le secret, publie endpoint et jeton puis lance le thread serveur. |
| `_write_endpoint()` | Écrit le JSON donnant notamment hôte et port du transport. |
| `_remove_stale_endpoint()` | Si l’endpoint répond, considère qu’un transport existe et refuse de l’écraser. Si l’endpoint est mal formé ou injoignable, le fichier périmé est supprimé. |
| `_serve()` | Accepte les connexions et traite les requêtes. Les clients sont servis séquentiellement par cette boucle. |
| `_handle_client(client)` | Lit une requête JSON, vérifie le jeton, appelle le handler du bus et écrit la réponse. La taille maximale d’une ligne est limitée à 1 Mio. |
| `is_ready()` | Indique si le serveur et son endpoint local sont prêts. |
| `request(endpoint_path, token_path, message, timeout=...)` | Fonction cliente : lit endpoint et jeton, n’accepte que l’hôte `127.0.0.1`, envoie une requête et attend sa réponse. |
| `stop()` | Ferme le serveur, arrête son thread et supprime l’endpoint seulement si le jeton correspond à celui de cette instance. |

### Endpoint et sécurité locale

Le fichier endpoint indique comment joindre le transport; le secret d’authentification est stocké séparément. Cela permet au moniteur local de se connecter sans exposer un port sur le réseau. Le transport ne constitue pas une authentification utilisateur ou une autorisation par rôle : tout processus local capable de lire le jeton peut agir comme client IPC. Il n’y a pas encore de TLS, de transport réseau entre machines, de gestion des droits par topic ni de protocole de découverte distant.

Le nom du chemin contient le mot `sockets`, mais la version actuelle est un **socket TCP loopback**, pas un socket Unix. Certains modules historiques utilisent encore un socket Unix dans `/tmp/masterapp_*.sock`; ils ne parlent pas ce protocole.

## Séquence d’un appel IHM

1. Le moniteur lit le JSON endpoint et le secret local.
2. Il ouvre une connexion TCP vers `127.0.0.1:port` et envoie une ligne JSON avec son topic et ses données.
3. `TransportIpc` vérifie l’authentification puis remet le message au callback `KernelBus.handle`.
4. Le bus appelle le handler du topic, par exemple `kernel.status` ou `registry.snapshot`.
5. Le résultat remonte au client, qui le met en forme pour l’écran.

## Limites observées

- Le KernelBus est actuellement synchrone : un handler lent bloque le client qui l’a demandé.
- Le serveur IPC traite les clients en série; ce n’est pas un serveur concurrent.
- `publish` déclenche l’aiguillage local; aucun abonnement ou broadcast n’est implémenté.
- Le JSON n’est pas versionné et le bus ne valide pas les contrats.
- Le transport est local seulement. Le réseau DHT/LAN et les échanges inter-instances ne sont pas branchés.
- L’endpoint et le secret sont des fichiers runtime, pas le registre applicatif ni une source d’état métier.

[Registre local](3)-Registre) · [IHM](5)-IHM) · [Chemins et fichiers de données](6)-Chemins-et-fichiers-de-données) · [Gestion des erreurs](16)-Gestion-des-erreurs) · [Problèmes connus et dette technique](9)-Problèmes-connus-et-dette-technique)
