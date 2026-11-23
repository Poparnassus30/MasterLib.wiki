# Système, configuration et gestionnaires

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Fichiers principaux : `system.py`, `system_config.py`, `system_subprocess.py`, `system_thread.py`, `system_control.py` sous `src/masterkernel/system`.

## Classe System — `system.py`

`System` assemble les objets système au démarrage : logger, `ManagerConfig`, UUID d’instance, `ManagerRegistre`, entrée de système/noyau/configuration et gestionnaires de sous-processus et threads.

| Méthode | Rôle et fonctionnement |
|---|---|
| `__init__(...)` | Construit les chemins et managers, charge la configuration et initialise les entrées principales du registre. |
| `request_shutdown(reason=...)` | Propage la demande d’arrêt au noyau/événement de fin. |
| `chemin_absolu(key, ...)` | Délègue la résolution de chemin aux conventions du système/configuration; certaines clés sont historiques et ne suivent pas toutes `Paths`. |
| `setup_logger(...)` | Configure le logger de l’application et son fichier. |
| `lancer_ecoute_clavier()` | Essaie d’utiliser pynput; sinon choisit l’écoute clavier dans le terminal. Prévoit des raccourcis de supervision. |
| `_ecoute_clavier_tty()` | Lit les commandes clavier depuis un TTY lorsqu’aucun hook global n’est disponible. |
| `verifier_et_installer_toutes_dependances()` | Parcourt des imports et peut installer des paquets via pip. Cette méthode n’est pas appelée par le démarrage courant; son activation automatique serait à encadrer. |
| `verifier_environnement_graphique()` | Détermine si un environnement graphique semble disponible. |

Les méthodes de découverte de nœuds, de connexion, d’envoi/réception de messages réseau et de mise à jour figurant dans un bloc de texte commenté ne sont pas des méthodes Python disponibles à l’import.

## ManagerConfig — `system_config.py`

Ce manager charge et surveille la configuration INI du projet. La configuration observée à ReineRouge est `config/config.ini`.

| Méthode / élément | Fonctionnement |
|---|---|
| `__init__(noyau_ref, ...)` | Résout le chemin de config, crée le fichier et son en-tête si nécessaire, parse l’INI, lit le chemin applicatif/venv et l’UUID. |
| `get_or_create_uuid()` | Cherche ou génère l’UUID de nœud. Le code contient des références à des attributs/méthodes de sauvegarde non définis dans cette classe; voir le bilan des défauts. |
| `get_python_path()` | Détermine l’interpréteur Python à partir de la configuration et de l’environnement. |
| `get(section, key, fallback=...)` | Lit une option avec une valeur de repli facultative. |
| `_ensure_config_file()` | Crée le fichier en cherchant un modèle de config, ou en générant le contenu minimal. |
| `_find_template()` | Cherche un modèle de configuration parmi les noms attendus. |
| `_minimal_config_text()` | Produit le contenu INI minimal utilisé en l’absence de modèle. |
| `_detect_venv_path()` | Détecte un chemin d’environnement virtuel. |
| `_header_text()` / `_ensure_header()` | Génèrent et garantissent la présence de l’en-tête MasterLib dans le fichier. |
| `_ensure_uuid_in_config()` | Garantit la présence d’un UUID dans la section node en modifiant le fichier si besoin. |
| `charger_config()` | Lit le fichier et prépare l’état en mémoire. |
| `config_modifiee_depuis_derniere_lecture()` | Compare la date de modification du fichier avec celle mémorisée et actualise la date suivie. |
| `recharger_config()` | Relit l’INI après modification externe. Le parser existant peut conserver des options supprimées si l’objet n’est pas réinitialisé avant la lecture. |
| `controle_maj_configuration()` | Boucle de surveillance périodique (attente de cinq secondes), recharge si le fichier change, met à jour le statut et le registre; intercepte et journalise les erreurs. |
| `push_config_status_to_registre(status, state=None, error=None)` | Met à jour l’entrée registre configuration et ignore les erreurs de mise à jour du registre pour ne pas tuer le watcher. |
| `set_valeur(section, key, value)` | Crée la section si nécessaire, fixe la valeur en mémoire et déclenche l’autosauvegarde si activée. |
| `sauvegarder()` | Écrit la configuration INI en tentant de préserver l’en-tête; les commentaires intérieurs du fichier ne sont pas préservés par ConfigParser. |
| `chemin_absolu(...)` | Convertit des chemins logiques en chemins de fichiers selon une table héritée; certaines entrées ne correspondent pas à `Paths`. |
| `chemin_module(name)` | Construit un chemin de module selon l’ancienne organisation. |

### Précautions avec la configuration

La surveillance d’un fichier confère un mécanisme de rechargement, pas une transaction de configuration globale. Chaque consommateur doit réagir proprement à un changement. Le rechargement, l’écriture simultanée et les valeurs retirées doivent être validés par des scénarios dédiés. La configuration INI ne constitue pas le registre de l’état vivant.

## ManagerSubprocess — `system_subprocess.py`

| Méthode | Fonctionnement |
|---|---|
| `__init__(system, registre, ...)` | Prépare la gestion des processus enfants et leur suivi. |
| `run(name, script_path=None, ...)` | Lance le script du module, crée ou actualise l’entrée du registre, conserve le processus; optionnellement ouvre une fenêtre terminal graphique. Le chemin par défaut est historique et suppose une structure de modules particulière. |
| `stop(name)` | Cherche l’entrée puis arrête le sous-processus; la version actuelle a des appels incompatibles avec les signatures de registre et `Popen`, donc cette voie doit être corrigée avant usage. |
| `stop_all()` | Demande l’arrêt de tous les processus suivis. |
| `is_alive(name)` | Vérifie si le processus suivi est encore vivant. |
| `est_enregistre_et_vivant(name)` | Croise l’existence de l’entrée et l’état du processus. |
| `list()` | Énumère les processus actuellement suivis. |
| `_verifier_socket_module(...)` | Interroge l’ancien endpoint local d’un module pour vérifier son état. |
| `_obtenir_pid_via_socket(...)` | Récupère un PID par l’ancien protocole de module. |

Le manager de sous-processus est distinct du processus MasterKernel géré par `ProjectController`. Les chemins de sockets qu’il utilise appartiennent à l’ancien protocole de module et ne sont pas l’endpoint IPC du noyau.

## ManagerThread — `system_thread.py`

| Méthode | Fonctionnement |
|---|---|
| `__init__(system, registre, ...)` | Initialise le suivi des threads créés. |
| `run(name, target, args=..., ...)` | Évite de lancer un doublon actif; enveloppe la cible pour inscrire l’entrée lorsqu’elle commence, capturer les exceptions et marquer l’état. Le thread est daemon. |
| `is_alive(name)` | Vérifie l’état du thread suivi. |
| `join_all(timeout=5)` | Attend au plus le délai donné chaque thread connu; n’arrête pas de force une cible qui ne coopère pas. |
| `list()` | Énumère les threads gérés. |

Le module importe largement le registre avec `from ... import *`, ce qui rend les dépendances moins visibles qu’un import nommé.

## Scanner de dépendances séparé — `system_control.py`

Ce fichier peut être lancé indépendamment, mais n’est pas le cycle de démarrage normal.

| Fonction | Fonctionnement |
|---|---|
| `setup_logger_brut(...)` | Configure un logger minimal avant l’initialisation complète du système. |
| `lister_fichiers_py(root)` | Parcourt les fichiers Python sous une racine. |
| `extraire_imports(path)` | Analyse les fichiers en AST et collecte les imports. |
| `verifier_et_installer(imports)` | Compare les imports aux modules disponibles et tente d’installer les manquants avec pip. L’analyse peut confondre modules standards, modules locaux et noms de distributions. |
| `main()` | Lance le scan autonome; le logger global dépend de son initialisation. |

Ce mécanisme ne devrait pas être déclenché automatiquement sans liste fiable de dépendances et sans choix explicite de l’utilisateur : un nom d’import ne correspond pas toujours au nom du paquet pip.

[Chemins et fichiers de données](https://github.com/Poparnassus30/MasterLib/wiki/6%29-Chemins-et-fichiers-de-donn%C3%A9es) · [Registre](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre) · [Démarrage et arrêt](https://github.com/Poparnassus30/MasterLib/wiki/2%29-D%C3%A9marrage-et-arr%C3%AAt) · [Gestion des erreurs](https://github.com/Poparnassus30/MasterLib/wiki/16%29-Gestion-des-erreurs) · [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique)
