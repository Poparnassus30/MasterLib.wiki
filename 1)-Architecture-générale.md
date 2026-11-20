# 1) Architecture générale

> **Référence :** branche dev, commit [4fac4f0](https://github.com/Poparnassus30/MasterLib/commit/4fac4f0a58808ede9b4abcea28888bb34ba5650e), consulté le 20 novembre 2026. Cette page décrit ce snapshot du code ; les fonctions prévues mais absentes sont marquées comme telles.

## 1.1 Rôle actuel

MasterLib est une distribution Python nommée masterlib (version 0.1.0, Python >=3.10). La commande master, déclarée dans pyproject.toml, prépare un espace projet et pilote un processus MasterKernel séparé. Le noyau initialise un registre en mémoire, un KernelBus local, un transport IPC, un système de configuration et des gestionnaires de threads/processus. La supervision Rich est un client facultatif. Le noyau démarre sans Rich.

Le dépôt mélange le chemin de démarrage opérationnel, des prototypes, des documents de conception et des fichiers vides. Cette page et les pages liées les distinguent.

## 1.2 Vue du chemin d’exécution

| Étape | Fichier | Responsabilité effectivement codée |
|---|---|---|
| CLI | [masterboot/cli.py](https://github.com/Poparnassus30/MasterLib/blob/4fac4f0a58808ede9b4abcea28888bb34ba5650e/src/masterboot/cli.py) | Parse init/start/status/stop/monitor et délègue au contrôleur. |
| Contrôle du projet | [masterboot/controller.py](https://github.com/Poparnassus30/MasterLib/blob/4fac4f0a58808ede9b4abcea28888bb34ba5650e/src/masterboot/controller.py) | Crée le workspace, lance le sous-processus, contrôle PID et readiness IPC, demande l’arrêt. |
| Runtime | [masterkernel/runtime.py](https://github.com/Poparnassus30/MasterLib/blob/4fac4f0a58808ede9b4abcea28888bb34ba5650e/src/masterkernel/runtime.py) | Construit Paths, System, Context, Kernel. |
| Système local | masterkernel/system/ | Configure logger, config.ini, UUID, registre et gestionnaires. |
| Noyau et bus | masterkernel/kernel/masterkernel.py et kernel_bus.py | Enregistre ping/status/registry.snapshot/kernel.shutdown et démarre le transport. |
| IPC | [masterservice/transport/ipc/transport_ipc.py](https://github.com/Poparnassus30/MasterLib/blob/4fac4f0a58808ede9b4abcea28888bb34ba5650e/src/masterservice/transport/ipc/transport_ipc.py) | TCP limité à 127.0.0.1, JSON Lines, authentification par jeton local. Pas de transport inter-machine. |
| Console Rich | masterkernel/kernel/kernel_ihm.py | Interroge statut et registre par IPC, affiche un snapshot en lecture seule. Processus client distinct. |

Cycle : master CLI → ProjectController → subprocess python -m masterkernel.runtime → Paths/System → Kernel/KernelBus → TransportIpc. Le contrôleur vérifie le démarrage avec kernel.status. La commande monitor est un autre processus client.

Le détail du cycle est dans [2) Démarrage et arrêt](2)-Démarrage-et-arrêt ; les données dans [3) Registre](3)-Registre et les messages dans [4) KernelBus et transport IPC](4)-KernelBus-et-transport-IPC.

## 1.3 Arborescence actuelle suivie dans Git

Les fichiers ci-dessous proviennent de l’arbre Git au commit référencé. Les dossiers data créés chez l’utilisateur n’appartiennent pas au dépôt. [vide] signale un fichier de zéro octet ; [squelette] un fichier qui ne fournit pas encore la capacité annoncée.

~~~text
MasterLib/
├── pyproject.toml
├── readme.md
├── EXEMPLE_UTILISATION.txt
├── templates/cli_project_stub.py
└── src/
    ├── masterboot/
    │   ├── __init__.py [vide]
    │   ├── cli.py
    │   ├── context.py [vide]
    │   ├── controller.py
    │   ├── kernel_launcher.py
    │   ├── workspace.py [vide]
    │   ├── sequence.txt
    │   └── scripts/{install_master.sh, prepare_workspace.sh}
    ├── masterkernel/
    │   ├── __init__.py [vide]
    │   ├── runtime.py
    │   ├── paths.py
    │   ├── kernel/
    │   │   ├── __init__.py [vide]
    │   │   ├── kernel_bus.py
    │   │   ├── kernel_ihm.py
    │   │   ├── kernel_ihm_web.py [squelette]
    │   │   ├── kernel_jobs.py [squelette]
    │   │   ├── kernel_module.py
    │   │   ├── kernel_services.py [vide]
    │   │   └── masterkernel.py
    │   └── system/
    │       ├── __init__.py [vide]
    │       ├── system.py
    │       ├── system_config.py
    │       ├── system_control.py
    │       ├── system_registre.py
    │       ├── system_subprocess.py
    │       └── system_thread.py
    ├── masterservice/
    │   ├── __init__.py [vide]
    │   ├── framework/{__init__.py [vide], FrameServices.py, serviceApi.py}
    │   ├── network/{__init__.py [vide], network_dht.py [vide], network_lan.py [vide], network_protocol.py [vide]}
    │   ├── node/{__init__.py [vide], noeud_manager.py [vide]}
    │   ├── service/{__init__.py [vide], security/{__init__.py [vide], service_nmap.py [squelette]}, vision/{__init__.py [vide], image_analasyseur.py [squelette]}}
    │   ├── storage/{__init__.py [vide], storage_blockchaine.py [vide]}
    │   ├── tools/{__init__.py [vide], control_dep.py [squelette]}
    │   └── transport/{ipc/{__init__.py [vide], transport_ipc.py}, transport_base [sans extension .py]}
    ├── mastermodule/
    │   ├── __init__.py [vide]
    │   ├── mastermodule_readme.md
    │   ├── contrat/{__init__.py [vide], mastermodule_contrat.py, mastermodule_contrat.txt}
    │   └── module/
    │       ├── __init__.py [vide]
    │       ├── module_bittensor/{ModuelBittensor.md, main.py [vide]}
    │       ├── module_capteur_co2/{.gitignore, CNoyau.py, CSonde.py, LICENSE, README.md, SondeCo2_client.py, SondeCo2_serveur.py}
    │       ├── module_cloudflare/{.gitignore, config.yml, main.py, readme.md, module_cloudflare/config.py, module_cloudflare/module_cloudflare.py}
    │       ├── module_ia/{__init__.py [vide], descripteur_module_ia.txt, readme.md}
    │       ├── module_outils_audit/{audit-reseau-linux.sh, audit-reseau.ps1, main.py}
    │       └── module_reinerouge/{__init__.py [vide], descripteur_module_reinerouge.txt, readme.md}
    └── masterstruct/
        ├── __init__.py
        ├── version.py
        ├── core/{__init__.py [vide], intent.py, prompt.py, result.py}
        ├── enums/{__init__.py [vide], categories.py, roles.py}
        └── schemas/{__init__.py [vide], events.py, knowledge.py, policy.py}
~~~

Les accolades regroupent des fichiers voisins pour alléger la présentation. Elles ne représentent pas des fichiers supplémentaires. Chaque chemin du dépôt est ainsi inventorié ; les symboles Python seront expliqués dans les pages du dictionnaire.

## 1.4 Rôle des paquets

### masterboot
Plan de contrôle déclenché par l’utilisateur. cli.py parse les commandes ; controller.py conduit la séquence réelle ; les scripts shell préparent ou installent. kernel_launcher.py est un lanceur générique ancien conservé dans le dépôt, non appelé par ProjectController. context.py et workspace.py sont vides.

### masterkernel
Processus noyau. runtime.py construit l’instance ; paths.py résout les chemins ; kernel/masterkernel.py relie System, KernelBus et IPC ; system/ regroupe configuration, registre, threads, processus et utilitaires. kernel_ihm.py est client Rich indépendant.

### masterservice
Contient le transport IPC utilisé, un framework plus ancien et des emplacements de services/réseau/stockage encore vides ou squelettiques. La présence d’un répertoire ne prouve pas que la capacité est démarrée ou intégrée au noyau.

### mastermodule
Contrat documentaire et prototypes/exemples. Plusieurs modules ne sont que des descripteurs ou des documents. Le scanner actuel contient des références incohérentes et n’est pas intégré au chemin de boot minimal.

### masterstruct
Types, enums et schémas de données. Le KernelBus actuel utilise des dictionnaires simples ; il ne valide pas encore systématiquement les schémas masterstruct.

## 1.5 Éléments prévus mais absents

- ServiceIhm et ClientIhm communs, mentionnés dans le README : pas de fichiers correspondants dans ce commit.
- Serveur Web : kernel_ihm_web.py ne contient aucun code exécutable.
- Blockchain, registre distribué et transport inter-machines : non implémentés ; storage_blockchaine.py est vide.
- La distribution installée s’appelle masterlib, mais aucun paquet importable src/masterlib/ n’existe. Cela ne doit pas être confondu avec le nom du projet Python.
- Les dossiers masterchaine, mastermodule/runtime, capacite, integration et interfaces évoqués dans certains textes sont absents de l’arborescence.
- kernel_module.py importe src/masterstruct/system/system_registre.py, qui n’existe pas ; le registre réel se trouve sous masterkernel/system/.

## 1.6 Index du dictionnaire

- [2) Démarrage et arrêt](2)-Démarrage-et-arrêt
- [3) Registre](3)-Registre
- [4) KernelBus et transport IPC](4)-KernelBus-et-transport-IPC
- [5) IHM](5)-IHM
- [6) Chemins et fichiers de données](6)-Chemins-et-fichiers-de-données
- [7) Commandes et diagnostic](7)-Commandes-et-diagnostic
- [8) Modules et extensions](8)-Modules-et-extensions
- [Dictionnaire du système et de la configuration](Dictionnaire-du-système-et-de-la-configuration)
- [Dictionnaire des services et transports](Dictionnaire-des-services-et-transports)
- [Dictionnaire des modèles masterstruct](Dictionnaire-des-modèles-masterstruct)
- [Inventaire des modules livrés](Inventaire-des-modules-livrés)
- [Écarts et dettes techniques observés](Écarts-et-dettes-techniques-observés)

**Règle de lecture :** le code versionné décrit ce qui est réellement exécuté. Les README et contrats peuvent décrire une intention future ; elle sera identifiée comme telle. Chaque page du dictionnaire annonce le commit qu’elle documente.
