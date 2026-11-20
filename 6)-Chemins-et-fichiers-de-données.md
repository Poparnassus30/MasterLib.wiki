# Chemins et fichiers de données

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Cette page décrit les chemins construits par `src/masterkernel/paths.py` et les fichiers produits par le démarrage. L’arborescence de `tree_project.txt` appartient au projet consommateur (ici ReineRouge), pas au registre MasterLib.

## Racine et choix local/XDG

La classe de données immuable `Paths` rassemble les chemins calculés pour une instance : racine applicative, données, configuration, cache, logs, registre, runtime, endpoint et journaux.

### Méthodes et règles de résolution

| Élément | Fonctionnement |
|---|---|
| `Paths.module_socket(module_name)` | Nettoie le nom du module pour en faire un nom de fichier et retourne un chemin sous `socket_dir`. Le nom finit par `.sock`; il ne prouve pas que le transport IPC actuel utilise un socket Unix. |
| `_default_app_root(explicit=None)` | Priorité : chemin explicite; variable `APP_PATH`; dossier du fichier `__main__`; sinon dossier courant. Les chemins sont développés puis résolus. |
| `_xdg_dirs(app_name)` | Sur Linux, construit les répertoires sous `XDG_DATA_HOME`, `XDG_CONFIG_HOME` et `XDG_CACHE_HOME` avec valeurs par défaut dans `~/.local/share`, `~/.config` et `~/.cache`. Sur Windows, utilise APPDATA et LOCALAPPDATA. |
| `build_paths(app_name, app_root=None, mode="auto")` | Résout la racine; permet à `MASTERSTRUCT_WORKSPACE=local` ou `MASTERSTRUCT_WORKSPACE=xdg` de forcer le mode; en mode auto, choisit local si `data/` ou `config/` existe à la racine, sinon XDG; calcule les chemins et crée les dossiers. |

## Arborescence en mode local

Pour l’instance ReineRouge, démarrée avec une racine explicite et en mode local :

~~~text
reinerouge/
├── config/
│   └── config.ini                  # configuration projet observée
└── data/
    ├── cache/                      # cache
    ├── logs/
    │   ├── masterboot.log          # journal du lanceur
    │   └── masterkernel.log        # journal du noyau
    ├── registry/
    │   └── registry.json           # persistance du registre après sauvegarde
    ├── runtime/
    │   └── masterkernel.pid        # PID géré par masterboot
    └── scan/
        ├── prepare_workspace.log   # sortie du script de préparation
        └── tree_project.txt        # inventaire du projet consommateur
~~~

Les fichiers affichés sont liés aux différentes couches : MasterLib définit chemins, journaux, PID et registre; le script de préparation du projet consommateur écrit les éléments sous `data/scan/`; la configuration `config/config.ini` vient de la racine projet et est lue par `ManagerConfig`. La présence d’un chemin dans cette arborescence dépend de la phase réellement exécutée.

## Valeurs concrètes calculées par build_paths

En mode local :

| Attribut | Valeur |
|---|---|
| `data_dir` | `<app_root>/data` |
| `config_dir` | `<app_root>/config` |
| `cache_dir` | `<app_root>/data/cache` |
| `logs_dir` | `<app_root>/data/logs` |
| `registry_dir` | `<app_root>/data/registry` |
| `registry_file` | `<app_root>/data/registry/registry.json` |
| `log_file` | `<app_root>/data/logs/masterkernel.log` |
| `runtime_dir` | `$XDG_RUNTIME_DIR/<app_name>`, sinon `/tmp/<app_name>` |
| `socket_dir` | `<runtime_dir>/sockets` |
| `master_endpoint` | `<socket_dir>/<app_name>.endpoint.json` |

Le dossier de runtime n’est pas sous `data/runtime/` dans `build_paths`. Le PID géré par `masterboot` est sous `data/runtime/`; l’endpoint IPC est sous le runtime système. Ce sont deux fichiers distincts utilisés par des couches distinctes.

Si la création de `socket_dir` déclenche `PermissionError`, la fonction bascule sur `/tmp/<app_name>/sockets`. Les autres erreurs de création de répertoire ne sont pas interceptées.

## Fichiers et qui les écrit

| Fichier | Auteur / rôle |
|---|---|
| `data/logs/masterboot.log` | Le contrôleur de démarrage ajoute les événements de préparation, lancement et arrêt. |
| `data/logs/masterkernel.log` | Le processus noyau journalise l’initialisation, les composants et les erreurs. |
| `data/runtime/masterkernel.pid` | PID utilisé par `ProjectController` pour statut et arrêt. Le lanceur vérifie la correspondance avec la commande du noyau avant de traiter le PID comme valide. |
| `data/registry/registry.json` | Sérialisation locale du registre lors de la sauvegarde appelée à l’arrêt propre. Il peut manquer avant le premier arrêt propre. |
| `<runtime>/sockets/<app>.endpoint.json` | Adresse et port du transport TCP loopback, écrits à son démarrage puis supprimés à son arrêt. |
| Fichier de secret IPC | Jeton séparé, lu par le client Rich; permissions utilisateur. Ce n’est ni le registre ni une information métier. |
| `data/scan/tree_project.txt` | Inventaire statique de l’arborescence du projet consommateur, produit par le script de préparation de ce projet. Ce n’est pas une base d’objets Python et ce n’est pas le registre. |
| `data/scan/prepare_workspace.log` | Journal de la préparation de l’espace consommateur. |

## Mode XDG

Si aucun dossier local `data/` ou `config/` n’existe à la racine et que le mode n’est pas forcé, les données et configuration sont placées sous les dossiers utilisateur XDG. Cela peut rendre les fichiers moins visibles depuis le dépôt du projet. `MASTERSTRUCT_WORKSPACE` est un nom d’environnement conservé dans le code; ce nom ne reflète pas exactement l’organisation actuelle sous `masterkernel`.

## Points de vigilance

- Le choix auto dépend de l’existence des dossiers au moment de l’appel. Ajouter `config/` fait basculer en mode local.
- `Paths.module_socket()` et des composants historiques parlent de noms de socket Unix, alors que le transport de noyau actuel est TCP loopback avec endpoint JSON et jeton.
- `ManagerConfig.chemin_absolu()` contient des conventions historiques qui ne sont pas toutes alignées sur les chemins de `Paths`.
- `registry.json` n’est pas consulté par Rich pour ses rafraîchissements vivants.

[Architecture générale](https://github.com/Poparnassus30/MasterLib/wiki/1%29-Architecture-g%C3%A9n%C3%A9rale) · [Registre local](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre) · [Démarrage et arrêt](https://github.com/Poparnassus30/MasterLib/wiki/2%29-D%C3%A9marrage-et-arr%C3%AAt)
