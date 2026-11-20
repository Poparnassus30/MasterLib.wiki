# Problèmes connus et dette technique

> **Audit statique du dépôt au 20 novembre 2026 — branche dev, commit de référence 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Cette page répertorie les écarts observables entre les fichiers présents et le chemin d’exécution actuel. Elle ne prétend pas remplacer une campagne de tests; les points sont classés selon leur impact prévisible.

## Bloquant ou probablement cassé si le composant est utilisé

| Priorité | Fichier / symbole | Problème observé | Effet probable |
|---|---|---|---|
| Élevée | `kernel_module.py : ModuleScanner.__init__` | Appelle `system.config_manager.get_config()`; cette méthode n’existe pas dans `ManagerConfig`. | Le scanner échoue dès son initialisation. |
| Élevée | `kernel_module.py : enregistrer_module_dans_registre` | Importe `ModuleEntry` depuis `masterstruct.system.system_registre`, chemin inexistant. La vraie classe est dans `masterkernel.system.system_registre`. | L’enregistrement du module échoue. |
| Élevée | `kernel_module.py : lancer_modules_actifs` | Une branche d’erreur référence `chemin` sans définition locale. | Une erreur de lancement peut produire un second `NameError` et masquer la cause initiale. |
| Élevée | `system_subprocess.py : ManagerSubprocess.stop` | Appelle `get_by_name(name, type_objet=...)`, alors que la méthode accepte le nom seul. Appelle aussi `proc.terminal()`, qui n’est pas une méthode de `subprocess.Popen`. | L’arrêt d’un sous-processus par cette voie est cassé; le processus peut rester actif. |
| Élevée | `system_config.py : ManagerConfig.get_or_create_uuid` | Référence `self.config_path` et des méthodes de sauvegarde qui ne correspondent pas à l’API définie par la classe. | Le chemin de création/récupération UUID peut échouer si cette méthode est appelée. |
| Moyenne | `mastermodule_contrat.py` | Fichier texte brut malgré l’extension `.py`; pas de classe ou contrat Python importable. | Un import du contrat ne donne pas une API exploitable; aucune validation n’est faite par le noyau. |

Ces points sont constatés en comparant les appels et définitions sur la branche de référence; ils ne sont pas corrigés par les modifications du Wiki.

## Composants présents mais non raccordés au démarrage actuel

| Élément | Situation actuelle |
|---|---|
| `ModuleScanner` | Non démarré dans le chemin de démarrage de `MasterKernel.run()`; donc ses fonctions de scan ne font pas partie du fonctionnement confirmé de l’instance. |
| `kernel_launcher.py : Launcher` | Classe de cycle de vie alternative avec plusieurs hooks vides; le CLI passe par `ProjectController` et `masterkernel.runtime`, pas par ce Launcher. |
| `system_control.py : main` | Scanner autonome d’imports/dépendances; pas appelé par le démarrage normal. |
| `System.verifier_et_installer_toutes_dependances()` | Méthode définie mais pas appelée pendant le démarrage connu. Elle parcourt le code et peut lancer pip; une activation future demanderait une politique explicite, pas une exécution implicite au boot. |
| `masterkernel/kernel/kernel_ihm_web.py` | Squelette/commentaire uniquement : pas de serveur, route, API, WebSocket ou rendu web. |
| `masterservice/framework/FrameServices.py` | Framework de module séparé et historique; il n’est pas le service de supervision actuel. |
| Réseau / stockage distribué | `network_dht.py`, `network_lan.py`, `network_protocol.py`, `noeud_manager.py` et `storage_blockchaine.py` sont vides ou non implémentés. |
| Modules IA / ReineRouge | Dossiers et documents présents, mais pas de service IA ou d’application métier exécuté par le noyau actuel. |

## Incohérences entre anciennes couches

- **Deux gestionnaires de threads/configuration/sockets** : `masterkernel.system.*` porte les classes actuelles; `FrameServices.py` embarque d’autres gestionnaires. Il faut choisir et documenter explicitement la couche soutenue avant d’étendre les deux.
- **Deux protocoles de transport** : le noyau utilise TCP loopback avec endpoint JSON et jeton; le framework de service historique et certains outils attendent des sockets Unix sous `/tmp/masterapp_*.sock`.
- **Chemins historiques** : `ManagerConfig.chemin_absolu()` référence des emplacements de type `modules/`, `logs/MasterApp.log` et registre sous configuration. `Paths` organise actuellement les données sous `data/`, et le registre sous `data/registry/registry.json`.
- **Nom d’environnement ancien** : `MASTERSTRUCT_WORKSPACE` pilote un mode de chemins dans `masterkernel/paths.py`, alors que `masterstruct` ne contient pas ce gestionnaire de chemins.
- **Arbre README non aligné** : certaines sections décrivent des packages et des capacités qui ne correspondent pas à l’arborescence réelle de `dev`. Le README contient aussi une feuille de route; il faut distinguer ses promesses de l’état livré.

## Méthodes / fonctions à vérifier ou probablement inutilisées

La présence d’un nom dans le code ne prouve pas qu’il soit exécuté. Le chemin de lancement tracé est CLI → contrôleur → runtime → noyau; les éléments suivants ne sont pas appelés par ce chemin identifié :

- `Launcher.run()`, `Launcher.restart_kernel()` et hooks de cycle de vie;
- `System.verifier_et_installer_toutes_dependances()` et `system_control.main()`;
- méthodes réseau/commentées dans `system.py` : mises à jour, découverte de nœuds, connexion et envoi/réception réseau. Elles sont dans un bloc de texte commenté, pas des méthodes disponibles à l’import;
- scan et lancement des modules par `ModuleScanner`;
- `ServiceApi.dispatch_request()` et son modèle d’API de service, non enregistrés dans le KernelBus actuel;
- les points d’entrée de contrats décrits dans `mastermodule_contrat.txt`;
- les composants distribués (DHT/LAN/blockchain) vides ou squelettiques.

Il faudra confirmer les usages avec une recherche d’appels et des tests de chemin avant suppression; le Wiki ne recommande pas de supprimer automatiquement ces éléments.

## Limites de conception à traiter avant extension

1. **Registre** : `lier_automatiquement` relie sur égalité/préfixe de nom, ce qui peut créer des relations fausses. La suppression par nom ne nettoie pas forcément les références stockées par UUID. `modifier` ne met pas toujours à jour `updated_at`; `set_state` peut conserver une ancienne erreur après rétablissement.
2. **Bus** : enveloppe minimale sans schéma/version; dispatch synchrone; `publish` ne fait pas de broadcast; pas d’abonnement ou de contrôle d’accès par topic.
3. **IPC** : les requêtes sont traitées séquentiellement. Le jeton local donne l’accès à tout processus capable de le lire; il n’y a pas encore d’autorisation par rôle ou par commande.
4. **IHM Rich** : demande état noyau et snapshot registre en deux appels, donc le rendu peut agréger des instants légèrement différents. Le client n’a pas de service de données partagé avec le web.
5. **Arrêt et persistance** : le registre JSON est sauvegardé à l’arrêt propre; un arrêt brutal peut ne pas laisser le dernier état. Le PID et l’endpoint IPC représentent des notions différentes et ne doivent pas être assimilés.
6. **Configuration** : recharger le même objet ConfigParser peut laisser des options supprimées externement si l’objet n’est pas réinitialisé; le suivi de modification et les erreurs de sauvegarde méritent un scénario dédié.

## Priorités de remise en état proposées

1. Corriger et valider le cycle des composants réellement utilisés (start/status/monitor/stop, transport, registre).
2. Fixer le contrat des chemins et configurer une seule API de configuration cohérente.
3. Décider si le gestionnaire de modules et le framework historique sont à garder, réécrire ou retirer; éviter d’en ajouter un troisième en parallèle.
4. Versionner et valider les messages du bus; préciser droits, erreurs et attentes temporelles.
5. Concevoir le ServiceIhm partagé puis des adaptateurs indépendants console et web, conformément à la page IHM.
6. N’implémenter blockchain, DHT et réseau qu’avec contrats et persistance explicitement conçus; ils ne sont pas des fonctions actuellement disponibles.


## Défauts relevés dans les modules applicatifs autonomes

Ces défauts concernent les prototypes présents dans src/mastermodule/module/; ils ne bloquent pas le démarrage MasterKernel actuel, puisque ces modules ne sont pas lancés par le chemin normal.

- **Cloudflare — point d’entrée non importable** : main.py importe module_cloudflare.cloudflare_client.CloudflareClient, mais le dépôt ne contient pas cloudflare_client.py; la classe est dans module_cloudflare.py. Config() cherche par défaut module_cloudflare.conf, alors que le dossier contient config.yml. Config._parse() attend des lignes KEY=VALUE, pas du YAML. Sans correction/câblage externe, le point d’entrée ne peut pas lire le fichier livré.
- **CO₂ — Python récent** : Sensor.receive() utilise time.clock(), supprimé depuis Python 3.8, donc incompatible avec Python >=3.10 annoncé par pyproject.toml.
- **CO₂ — calibration** : SondeCalibration() transmet un entier à send(), qui appelle len(command); la méthode échoue.
- **CO₂ — socket client** : MySocket référence socket.AF_INET alors que seul l’alias s est importé; plusieurs méthodes omettent self et le client réseau est en plus commenté dans SondeCo2_client.py.
- **CO₂ — statut et mesures** : le client manipule l’état du capteur comme attribut de classe à un endroit et variable locale à un autre, et lance deux mesures par cycle.
- **CO₂ — interface serveur** : les threads socket modifient directement des widgets Tkinter; les mises à jour d’interface doivent être renvoyées au thread graphique. Aucun arrêt propre du serveur n’est défini.
- **CO₂ — chemins fixes** : l’écriture de mesures vise un chemin absolu sous /home/pi; il ne correspond pas à l’espace projet MasterLib et dépend d’un répertoire externe.
- **Bittensor, IA et ReineRouge** : les fichiers d’entrée sont vides ou squelettiques; les noms de dossiers ne signalent pas une capacité active.

Détail des méthodes et limites : [Dictionnaire des modules applicatifs](https://github.com/Poparnassus30/MasterLib/wiki/13%29-Dictionnaire-des-modules-applicatifs).

[Architecture générale](https://github.com/Poparnassus30/MasterLib/wiki/1%29-Architecture-g%C3%A9n%C3%A9rale) · [IHM](https://github.com/Poparnassus30/MasterLib/wiki/5%29-IHM) · [Modules et extensions](https://github.com/Poparnassus30/MasterLib/wiki/8%29-Modules-et-extensions) · [Services historiques](https://github.com/Poparnassus30/MasterLib/wiki/10%29-Services-et-framework-historique)
