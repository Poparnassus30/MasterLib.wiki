# Modules et extensions

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Cette page inventorie les modules réellement présents dans `src/mastermodule` et les mécanismes qui sont censés les détecter. La présence d’un dossier ou d’une documentation ne signifie pas que le module s’exécute dans le noyau.

## Détection et lancement prévus dans le code

Le mécanisme est dans `src/masterkernel/kernel/kernel_module.py`, classe `ModuleScanner` : il parcourt un répertoire de modules, lit leur configuration, marque les modules actifs et tente de démarrer ceux qui sont activés. Cette classe n’est **pas démarrée par le chemin actuel de lancement du noyau**. En outre, plusieurs dépendances de cette classe ne correspondent pas à l’API actuelle; elle ne doit donc pas être considérée comme un gestionnaire de plugins opérationnel.

| Méthode | Rôle tel qu’écrit |
|---|---|
| `__init__(system)` | Conserve le système et tente de déterminer le répertoire et la configuration des modules. L’appel à `config_manager.get_config()` n’existe pas dans `ManagerConfig`; l’initialisation est donc incompatible. |
| `prompt_x(...)` | Texte descriptif/prompt prévu autour des modules; pas un contrat exécutable. |
| `lister_modules_disponibles()` | Énumère des dossiers dans le chemin de modules. |
| `mettre_a_jour_config(...)` | Ajoute les modules trouvés à la configuration, désactive les nouveaux par défaut, signale les modules absents et enregistre la configuration. |
| `lancer_modules_actifs()` | Parcourt la configuration et demande au gestionnaire de sous-processus de lancer les modules activés. |
| `enregistrer_module_dans_registre(...)` | Essaie de créer une entrée ModuleEntry, mais importe cette classe d’un chemin `masterstruct.system.system_registre` qui n’existe pas dans l’arborescence actuelle. |
| `run()` | Boucle de scan périodique tant que le scanner et le système sont actifs. |
| `lancer_scan_initial()` | Déclenche un scan de modules au démarrage. |
| `stop()` | Demande l’arrêt de la boucle de scan. |

Une branche d’erreur de lancement utilise aussi le nom `chemin` sans qu’il soit défini dans cette branche. Même après correction des chemins, il faudra raccorder explicitement le scanner au noyau et vérifier le contrat de lancement avant de s’appuyer dessus.

## Dossiers de modules présents

| Dossier | Contenu réel observé | État |
|---|---|---|
| `module_bittensor/` | `main.py` vide et notes de conception. | Prototype non exécutable. |
| `module_capteur_co2/` | `CNoyau.py`, `CSonde.py`, `SondeCo2_client.py`, `SondeCo2_serveur.py`, README et licence; dépend du matériel Raspberry Pi/I²C et de bibliothèques dédiées. | Code expérimental autonome, non chargé automatiquement par le noyau actuel. |
| `module_cloudflare/` | `main.py`, `config.yml`, `readme.md` et paquet interne `module_cloudflare/` contenant `config.py` et `module_cloudflare.py`. | Code autonome, avec incohérence d’import dans son point d’entrée; pas un plugin branché au registre/bus.
| `module_ia/` | Documentation et fichier d’initialisation vide. | Documentation d’intention, pas de cortex IA opérationnel. |
| `module_outils_audit/` | Script Python et scripts shell/PowerShell d’audit. | Outils ponctuels, pas une extension intégrée au cycle du noyau. |
| `module_reinerouge/` | Descripteur et documentation. | Pas d’implémentation métier chargée par MasterLib. |
| `contrat/` | Documents décrivant des messages de module. | Spécification de travail; pas d’application runtime du contrat. |

## Contrat de module : état réel

`src/mastermodule/contrat/mastermodule_contrat.txt` décrit des messages et attentes de modules. Le fichier homonyme `mastermodule_contrat.py` est en réalité du texte brut malgré son extension Python : il ne fournit ni classe importable ni validation. La couche noyau ne vérifie donc pas actuellement que les modules respectent ce contrat.

Le framework historique sous `src/masterservice/framework/` peut lancer des objets module par ses propres classes, mais il n’est pas raccordé au démarrage courant de MasterKernel et utilise un protocole de socket différent. Voir la page des services.

## Prochain contrat utile à concevoir

Avant d’activer l’auto-détection, définir et tester :

- format et emplacement du manifeste de module;
- nom, version, dépendances, capacités et points d’entrée;
- messages de santé, démarrage et arrêt;
- topics et schémas IPC autorisés;
- droits d’accès et limites de ressources;
- représentation des modules dans le registre;
- politique d’erreur, arrêt et redémarrage.

Cette liste est une proposition d’architecture, pas une description du code livré.

[Architecture générale](https://github.com/Poparnassus30/MasterLib/wiki/1%29-Architecture-g%C3%A9n%C3%A9rale) · [KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC) · [Registre](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre) · [Services historiques](https://github.com/Poparnassus30/MasterLib/wiki/10%29-Services-et-framework-historique)
