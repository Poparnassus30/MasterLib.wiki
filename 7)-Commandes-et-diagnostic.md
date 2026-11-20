# Commandes et diagnostic

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** La commande console `master` est l’entrée utilisateur déclarée par `pyproject.toml` et implémentée dans `src/masterboot/cli.py`.

## Vérifier quel exécutable et quel code sont utilisés

Quand plusieurs environnements Python ou installations pipx coexistent, vérifier la commande et l’interpréteur évite de diagnostiquer le mauvais checkout :

~~~bash
command -v master
head -n 1 "$(command -v master)"
~~~

Pour afficher d’où viennent les modules importés dans l’environnement pipx :

~~~bash
"$HOME/.local/share/pipx/venvs/masterlib/bin/python" - <<'PY'
import masterboot.cli
import masterkernel.runtime
import masterkernel.kernel.masterkernel
import masterkernel.system.system_config

for module in (
    masterboot.cli,
    masterkernel.runtime,
    masterkernel.kernel.masterkernel,
    masterkernel.system.system_config,
):
    print(f"{module.__name__} -> {module.__file__}")
PY
~~~

Le résultat doit montrer les chemins attendus dans le clone MasterLib utilisé. L’installation editable peut faire importer les sources du dépôt; cela ne signifie pas que le projet métier et le dépôt MasterLib sont le même répertoire.

## Cycle de commande classique

~~~bash
master init reinerouge --project-root "$HOME/github/reinerouge"
master start reinerouge --project-root "$HOME/github/reinerouge"
master status --project-root "$HOME/github/reinerouge"
master monitor reinerouge --project-root "$HOME/github/reinerouge" --once
master stop --project-root "$HOME/github/reinerouge"
~~~

- `init` prépare la configuration de base si nécessaire et appelle le contrôleur de projet.
- `start` exécute le script de préparation du workspace, puis lance `masterkernel.runtime` en arrière-plan. Il attend que le PID et le transport répondent pour annoncer le noyau prêt.
- `status` vérifie le PID suivi et son processus noyau. Il peut aussi rapporter l’état du noyau via IPC selon les informations accessibles.
- `monitor` est un client distinct : `--once` affiche une seule lecture; sans cette option il rafraîchit continuellement jusqu’à `Ctrl+C`.
- `stop` demande un arrêt ordonné par le topic IPC de shutdown et attend la fin du processus.

Depuis la racine du projet, `--project-root` peut être omis. Il est montré ici explicitement pour que les commandes restent reproductibles depuis n’importe quel terminal.

## Aides et options

`master --help` affiche l’aide globale. Les sous-commandes ont chacune leur aide, par exemple `master start --help` et `master monitor --help`. L’analyse des arguments et les fonctions `_cmd_init`, `_cmd_start`, `_cmd_status`, `_cmd_stop` et `_cmd_monitor` se trouvent dans `src/masterboot/cli.py`.

Le projet définit également une entrée `masterboot` pointant vers la même fonction CLI. Le lancement documenté et utilisé est `master`.

## Journaux utiles

| Fichier | À regarder pour |
|---|---|
| `data/logs/masterboot.log` | Préparation, PID lancé, disponibilité du noyau, demande de stop, nettoyage de PID périmé. |
| `data/logs/masterkernel.log` | Initialisation système, démarrage transport/bus, exceptions et état du noyau. |
| `data/scan/prepare_workspace.log` | Sortie du script préparant le workspace projet. |
| `data/scan/tree_project.txt` | Inventaire statique du code du projet consommateur. |

~~~bash
tail -n 80 "$HOME/github/reinerouge/data/logs/masterboot.log"
tail -n 100 "$HOME/github/reinerouge/data/logs/masterkernel.log"
~~~

## Diagnostic rapide selon le symptôme

### « PID file already exists » ou « refuse to start »

Le contrôleur refuse de lancer un second noyau si le fichier PID correspond à un processus vivant. S’il s’agit d’un PID périmé, la logique de start peut le supprimer après vérification. Vérifier le PID avant de supprimer manuellement un fichier :

~~~bash
master status --project-root "$HOME/github/reinerouge"
ps -p <PID> -o pid,ppid,stat,etime,cmd
~~~

Ne supprimer `data/runtime/masterkernel.pid` que si le processus associé n’existe plus. Ne pas tuer aveuglément un PID réutilisé par un autre programme.

### Le noyau tourne mais le monitor affiche Connection refused

Le client Rich se connecte à l’endpoint défini par `Paths.master_endpoint` et lit le jeton associé. Vérifier le journal noyau et les fichiers runtime sous `$XDG_RUNTIME_DIR/reinerouge/sockets/` (sur la session Linux usuelle) ou sous `/tmp/reinerouge/sockets/` si le fallback de permissions a été déclenché. Le PID seul ne prouve pas que le transport est prêt.

### La commande stop répond, mais status semble ancien

Le statut de processus et la disponibilité IPC sont deux vérifications différentes. Après l’arrêt, vérifier aussi `ps -p <PID>`, l’endpoint et le journal. Un PID périmé doit être nettoyé par le prochain démarrage; un fichier PID seul n’est pas la preuve qu’un noyau est vivant.

### Imports introuvables

Vérifier d’abord `command -v master`, le shebang de cette commande et les chemins Python imprimés ci-dessus. Cela permet de distinguer une erreur de code d’un environnement pipx ou d’une installation pointant sur une autre version.

## Ce que ces commandes ne font pas

- `master monitor` ne démarre ni ne redémarre le noyau.
- `Ctrl+C` dans le moniteur Rich ferme le moniteur; pour arrêter le noyau, utiliser `master stop`.
- Le moniteur ne lit pas `data/registry/registry.json` pour son état en direct; il demande des réponses IPC au registre en mémoire.
- `master` n’est pas encore une interface de gestion blockchain ou de nœuds distants.

[Démarrage et arrêt](https://github.com/Poparnassus30/MasterLib/wiki/2%29-D%C3%A9marrage-et-arr%C3%AAt) · [IHM](https://github.com/Poparnassus30/MasterLib/wiki/5%29-IHM) · [Chemins et fichiers de données](https://github.com/Poparnassus30/MasterLib/wiki/6%29-Chemins-et-fichiers-de-donn%C3%A9es)
