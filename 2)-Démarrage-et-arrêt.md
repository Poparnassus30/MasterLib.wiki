# 2) Démarrage et arrêt

> Code lu au commit [4fac4f0](https://github.com/Poparnassus30/MasterLib/commit/4fac4f0a58808ede9b4abcea28888bb34ba5650e). Fichiers centraux : masterboot/cli.py, masterboot/controller.py, masterkernel/runtime.py et masterkernel/kernel/masterkernel.py.

## 2.1 Commandes exposées

La commande système master et son alias masterboot pointent vers masterboot.cli:main dans pyproject.toml. Les commandes exactes sont :

~~~bash
master init reinerouge --project-root "$HOME/github/reinerouge"
master start reinerouge --project-root "$HOME/github/reinerouge"
master status --project-root "$HOME/github/reinerouge"
master monitor reinerouge --project-root "$HOME/github/reinerouge" --once
master stop --project-root "$HOME/github/reinerouge"
~~~

Depuis la racine du projet, --project-root peut être omis : le répertoire courant est choisi. start peut prendre un project_name facultatif ; status et stop aussi. monitor dispose de --once. Seul start expose --config et --debug dans le parser ; le chemin config est enregistré par ProjectController mais n’est pas consommé ailleurs dans son code actuel.

## 2.2 Fonctionnement des fonctions CLI

| Fonction | Rôle et déroulement |
|---|---|
| _build_parser() | Construit argparse et les sous-commandes init, start, status, stop, monitor. Déclare nom projet optionnel, racine projet, config et flags selon la commande. N’exécute pas de logique noyau. |
| _resolve_project_root(value) | Développe le chemin explicite et le résout ; si absent, retourne le cwd résolu. |
| _resolve_config_path(root, value) | Retourne le chemin config explicite ou root/config_projet.ini s’il existe ; sinon None. |
| _set_boot_env(debug) | Si debug=True, met MASTERBOOT_DEBUG=1 dans l’environnement du processus CLI. |
| _cmd_start(args) | Résout le projet, importe ProjectController tardivement, le construit, appelle start(). En cas d’exception, affiche l’erreur et traceback, retourne 1. Un ancien bloc de journalisation commenté ne s’exécute pas. |
| _cmd_status(args) | Construit le contrôleur, appelle status(), affiche la chaîne retournée, retourne 0 même si l’état affiché indique une panne IPC. |
| _cmd_stop(args) | Délègue l’arrêt au contrôleur. La logique d’arrêt est dans controller.py. |
| _cmd_monitor(args) | Résout les chemins d’endpoint et lance KernelIhm en mode continu ou une seule fois. L’affichage Rich est un client, pas le noyau. |
| _cmd_init(args) | Construit ProjectController et appelle init_project(). Dans ce commit, cela crée principalement le workspace ; cela ne génère pas le template d’application métier. |
| main(argv=None) | Parse les arguments, choisit la fonction correspondant à la sous-commande et retourne son code de sortie. Utilisé aussi par python -m masterboot.cli. |

La page [7) Commandes et diagnostic](7)-Commandes-et-diagnostic) reprend les usages et les symptômes de panne.

## 2.3 Chemins de boot et helpers du contrôleur

BootPaths est une dataclass centrée sur project_root. Ses propriétés calculent data, logs, runtime, scan, masterboot.log, masterkernel.log et masterkernel.pid. Elles ne créent rien elles-mêmes.

| Fonction | Rôle et effets de bord |
|---|---|
| _append_line(path, line) | Crée le parent puis ajoute une ligne UTF-8 avec un saut de ligne normalisé. |
| _log(paths, msg) | Écrit dans masterboot.log et sur stdout, flush immédiat. |
| _ensure_workspace(paths) | Crée racine projet et dossiers data/logs, runtime, scan. Idempotent grâce à mkdir(..., exist_ok=True). |
| _run_prepare_workspace_sh(root, paths) | Cherche le script livré dans src/masterboot/scripts. S’il existe, lui transmet PROJECT_ROOT, WORKSPACE, LOG_FILE, redirige sa sortie vers data/scan/prepare_workspace.log. L’absence du script est journalisée et ignorée. |
| _start_kernel(root, name, paths) | Construit la commande Python -m masterkernel.runtime avec mode chemins local, passe MASTER_KERNEL_BACKGROUND=1, redirige les logs et écrit le PID. Retourne subprocess.Popen. |

Le script prepare_workspace.sh du dépôt peut réaliser un scan de fichiers et produire tree_project.txt. Ce fichier est un inventaire de travail, pas le registre d’état.

## 2.4 ProjectController : API de contrôle de l’instance

### Construction

__init__(project_root, project_name, config_path) normalise le root, déduit le nom depuis le dossier si absent, mémorise config_path (par défaut config_projet.ini) et crée BootPaths.

### Fonctions

| Fonction | Fonctionnement |
|---|---|
| _confirm_before_start(paths, name, root) | Demande confirmation seulement si MASTER_CONFIRM=1 et stdin est un TTY. Affiche les paramètres du projet ; seule la lettre Y confirme. Si stdin n’est pas un terminal, poursuit automatiquement. |
| init_project() | Appelle _ensure_workspace et écrit un log init. Ne crée pas config_projet.ini malgré certaines descriptions de README/exemple. |
| _runtime_paths() | Appelle build_paths avec le nom logique, le root du projet et mode local. Sert surtout à trouver l’endpoint IPC. |
| _pid_matches_kernel(pid) | Avec psutil, vérifie que le PID existe et que sa ligne de commande contient masterkernel.runtime et le root attendu. AccessDenied est traité prudemment comme correspondance possible. |
| _kernel_request(topic, data) | Appelle TransportIpc.request sur master_endpoint avec source masterboot, données et timeout d’une seconde. |
| start() | Nettoie un PID périmé ou refuse un démarrage si le bon noyau existe déjà ; initialise les dossiers ; exécute le script de préparation ; démarre le processus ; attend au plus 10 s que kernel.status renvoie ok et running. En cas d’échec, termine le processus, retire le PID et retourne 1. |
| status() | Vérifie existence/validité du PID et identité du processus. Ensuite interroge le noyau. Peut rapporter RUNNING (IPC not responding) si le processus existe mais que l’endpoint ne répond pas : existence du processus et santé du bus sont deux mesures distinctes. |
| stop() | Envoie kernel.shutdown avec raison masterboot_stop ; attend jusqu’à 10 s ; utilise terminate puis kill en dernier recours. Supprime le fichier PID à la fin. Si l’IPC échoue, essaie d’arrêter le processus directement. |

### Séquence start détaillée

1. Si masterkernel.pid existe, parse le PID. Une valeur invalide est supprimée.
2. Si psutil confirme qu’il s’agit du noyau pour ce projet, start refuse le doublon. Si le PID ne correspond pas, le fichier périmé est supprimé.
3. Les dossiers de données sont créés et le script de préparation optionnel est lancé.
4. _start_kernel lance le runtime en subprocess et écrit le PID.
5. Le contrôleur sonde kernel.status pendant 10 secondes, toutes les 0,2 s environ. La réussite exige réponse IPC ok et running=True.

### Séquence stop détaillée

1. Si aucun PID ne se trouve dans le fichier, stop est idempotent et retourne 0.
2. Si le PID est invalide ou périmé, le fichier est nettoyé sans tuer un processus sans lien.
3. Sinon, la requête kernel.shutdown demande un arrêt propre.
4. Kernel arrête les processus enfants, ferme le bus/transport, attend les threads et sauvegarde le registre.
5. ProjectController attend le processus puis nettoie le PID. Si l’arrêt dépasse le délai, il force kill.

## 2.5 Runtime et Kernel

### runtime.py

- Context : dataclass qui transporte app_core, Paths et System vers le Kernel.
- run(app_core, app_name, app_root, paths_mode) : choisit un nom, appelle build_paths, crée System, assemble Context, instancie Kernel et retourne Kernel.run().
- main(argv) : parse --project-root, --app-name et --paths-mode auto/local/xdg. Crée DefaultAppCore minimal et appelle run().
- DefaultAppCore : objet minimal avec un attribut name ; ce n’est pas encore un chargeur d’application métier ou de plugins.

### masterkernel.py

- Kernel.__init__(ctx) : exige ctx.system et ctx.paths ; lie shutdown_cb ; retrouve l’entrée kernel dans le registre ; définit son PID ; instancie KernelBus ; inscrit kernel.ping, kernel.status, registry.snapshot et kernel.shutdown ; crée TransportIpc et le démarre via bus.start(). Les erreurs de démarrage marquent les entrées transport/kernel CRASHED puis sont relancées.
- _handle_status(message) : renvoie nom application, PID, état, running/stopping, heure de démarrage et état config.
- _handle_registry_snapshot(message) : sérialise toutes les entrées du registre dans une réponse entries. Les messages ne sont pas encore filtrés par permissions.
- _handle_shutdown(message) : lit data.reason et planifie stop après 0,2 s pour laisser partir l’accusé IPC.
- run() : met l’état kernel à RUNNING, inscrit et lance le thread watch_config, attend l’événement shutdown. KeyboardInterrupt déclenche stop().
- stop(reason) : verrouille l’arrêt pour éviter les doublons, réveille l’attente, marque les états, arrête processus gérés, bus/transport et threads, sauvegarde registry.json, journalise les erreurs sans abandonner le reste du nettoyage.

## 2.6 Lanceur conservé mais non appelé

masterboot/kernel_launcher.py contient LauncherConfig et Launcher, avec run, stop, hooks before/after, check_update, restart_kernel, start_kernel, wait, création de dossiers et logs. Dans le chemin courant, ProjectController.start() appelle directement _start_kernel ; aucune référence à Launcher n’apparaît dans masterboot/controller.py. Les hooks sont majoritairement vides et check_update retourne False. Il faut donc le considérer comme une ancienne abstraction/infrastructure non raccordée, pas comme le mécanisme d’exécution actuel.

## 2.7 Écarts documentaires à retenir

- Le texte d’exemple promet config_projet.ini ; le code actuel n’en crée pas le fichier et ManagerConfig utilise config/config.ini.
- L’option --config est acceptée pour start/status/stop mais ProjectController n’utilise pas sa valeur dans le cycle de vie.
- status peut retourner code CLI 0 alors qu’il indique STOPPED ou IPC indisponible ; son texte doit être lu.
- Le statut RUNNING signifie que le PID correspond au runtime ; l’ajout de state=RUNNING dépend en plus d’une réponse IPC valide.

Pages liées : [6) Chemins et fichiers de données](6)-Chemins-et-fichiers-de-données, [4) KernelBus et transport IPC](4)-KernelBus-et-transport-IPC, [Écarts et dettes techniques observés](Écarts-et-dettes-techniques-observés).
