# Diagnostic de la version examinée

> **Périmètre :** branche `dev`, commit `4fac4f0a58808ede9b4abcea28888bb34ba5650e` (20 novembre 2026). Le commit porte le message « MAJ du readme.md pour la partie mise en place du serviceIhm ». Cette page photographie les constats sur le code de cette version ; elle ne décrit pas une cible future.
>
> **Méthode :** diagnostic statique du dépôt, complété par les manipulations et captures d’écran rapportées pendant la session du 20 novembre. Aucun test automatisé n’a été exécuté pour rédiger cette page. Les observations runtime sont donc des essais manuels rapportés, pas un résultat de CI attaché au SHA.

## 1. Ce qui a été observé fonctionner

Pendant l’essai manuel rapporté :

1. `master start reinerouge --project-root "$HOME/github/reinerouge"` prépare l’espace de travail et démarre le noyau en arrière-plan.
2. La commande annonce que le noyau est prêt avec un PID et le transport IPC.
3. `master status` renvoie `RUNNING` pour ce PID.
4. `master monitor reinerouge --project-root "$HOME/github/reinerouge" --once` interroge le noyau et affiche l’état global ainsi que les entrées du registre dans Rich.
5. `master stop --project-root "$HOME/github/reinerouge"` demande l’arrêt au noyau ; le terminal affiche que l’arrêt propre a été accepté, puis que le noyau est arrêté.
6. Un redémarrage crée un nouveau PID et le moniteur affiche de nouveau les états.

**Diagnostic :** le parcours local de base — lancement, état, interrogation par IPC, affichage Rich, arrêt propre et redémarrage — a fonctionné dans cet essai. C’est un signal positif sur le chemin de démarrage actuel, mais cela ne valide pas les composants non sollicités par ce parcours.

## 2. Message rouge « Connection refused » après l’arrêt

Une capture montre le moniteur Rich affichant `Transport local indisponible : [Errno 111] Connection refused` après que le noyau a été arrêté.

**Cause la plus probable, cohérente avec le fonctionnement observé :** le moniteur tente une connexion au transport IPC alors que le noyau a fermé son écouteur. La connexion est alors refusée. Cela ne signifie pas à lui seul que `master stop` a échoué : dans le même essai, la commande avait confirmé l’arrêt du noyau.

**Problème restant :** l’interface traite cet état comme une erreur de transport, au lieu de le présenter comme un état normal « noyau arrêté / hors ligne ». Le comportement de reconnexion automatique du moniteur après un redémarrage n’a pas été établi par les captures.

**Suite proposée :** faire représenter explicitement l’absence du noyau dans le modèle d’état de supervision ; Rich pourrait alors afficher « arrêté » et réessayer la connexion à intervalle défini, sans confondre arrêt attendu et panne IPC.

## 3. Ancien message « No module named 'MasterLib' »

Des journaux antérieurs de la session contenaient `Impossible d’importer TransportIpc : No module named 'MasterLib'`. Plus tard, le démarrage a fonctionné et le moniteur a montré le transport IPC prêt.

**Diagnostic prudent :** ce message correspond à un essai antérieur ou à une version de code antérieure au démarrage qui a réussi. Les éléments disponibles ne permettent pas de l’attribuer avec certitude au commit `4fac4f0`, ni d’affirmer une cause précise. Il ne faut donc pas le considérer comme un défaut encore reproduit dans cette version sans refaire l’essai sur le commit exact.

## 4. Défauts statiques encore à traiter

Ces points proviennent de la lecture du code de cette version. Ils peuvent rester invisibles lors du démarrage minimal, car les chemins concernés ne sont pas appelés dans l’essai manuel ci-dessus.

| Zone | Constat dans le code | Diagnostic / effet probable | Rapport avec le démarrage testé |
|---|---|---|---|
| Découverte de modules — `ModuleScanner` | Appel à `ManagerConfig.get_config()`, méthode absente de la classe examinée. | Le scanner risque d’échouer dès cette étape. | Pas bloquant si le scanner n’est pas raccordé au démarrage normal. |
| Découverte de modules — import de `ModuleEntry` | Import depuis `masterstruct.system.system_registre`, alors que le registre système se trouve dans `masterkernel.system.system_registre`. | Import susceptible d’échouer avant le scan. | Même réserve : le parcours de démarrage testé ne prouve pas que le scanner s’exécute. |
| Découverte de modules — branche d’erreur | Référence à `chemin`, nom qui n’est pas défini dans cette branche. | Une erreur de scan peut être masquée par une seconde exception. | Défaut latent, à confirmer en exécutant le scanner. |
| Arrêt de sous-processus — `ManagerSubprocess.stop()` | Appel de `get_by_name` avec un argument non accepté, puis appel à `terminal()` sur un objet `subprocess.Popen`. | Le chemin d’arrêt de ces sous-processus ne correspond pas à l’API utilisée et peut lever une exception. | Ne remet pas en cause l’arrêt propre du noyau observé, qui passe par un autre chemin. |
| Configuration — UUID | `get_or_create_uuid()` se réfère à des attributs ou méthodes de chemin/sauvegarde absents dans la classe examinée. | La création ou la persistance de l’UUID risque d’échouer si cette méthode est appelée. | Non démontré dans l’essai de démarrage. |
| Contrat d’extension | `mastermodule_contrat.py` contient du texte descriptif, pas un module Python importable. | Le fichier ne peut pas servir tel quel de contrat exécutable/importable. | Sans impact sur le démarrage minimal tant qu’il n’est pas importé. |

Ces constats sont des incohérences entre appels et définitions dans le code. Leur manifestation exacte dépend de l’exécution de chaque chemin ; les effets du tableau sont des conséquences probables, pas des erreurs observées durant le test de démarrage.

## 5. Prototypes et composants non raccordés

- **Modules métier :** les modules applicatifs présents dans le dépôt ne sont pas chargés par le parcours de démarrage actuel de MasterKernel. Le démarrage réussi ne démontre donc pas qu’ils sont opérationnels.
- **Cloudflare :** le point d’entrée du module importe un fichier client qui n’est pas présent sous le nom attendu. Le module ne peut pas être considéré comme vérifié tant que l’import et sa configuration ne sont pas alignés.
- **Capteur CO₂ :** le prototype comporte plusieurs défauts d’API et de compatibilité (dont l’usage de `time.clock()`, supprimé des versions récentes de Python), ainsi qu’un chemin matériel figé. Il n’est pas démontré fonctionnel sur l’environnement courant.
- **IHM web et données communes :** `kernel_ihm_web.py` est un squelette. Le service de données partagé entre interfaces est une conception en cours, pas une capacité livrée.
- **Réseau distribué / blockchain :** les briques décrites comme objectifs ne constituent pas un transport distribué opérationnel dans cette version.
- **Composants historiques :** plusieurs anciennes classes et outils existent sans être raccordés au flux normal. Leur présence dans l’arborescence ne signifie pas qu’ils participent au runtime.

Voir aussi [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique) et [Dictionnaire des modules applicatifs](https://github.com/Poparnassus30/MasterLib/wiki/13%29-Dictionnaire-des-modules-applicatifs).

## 6. Diagnostic global

À cette version, MasterLib possède un **socle local de supervision qui a démarré et s’est arrêté correctement lors de l’essai manuel rapporté**. Le message rouge vu après l’arrêt est compatible avec un moniteur qui perd normalement son serveur IPC ; c’est surtout la représentation de l’état hors ligne qui mérite d’être améliorée.

Le démarrage de base ne doit pas être confondu avec la validation de tout le dépôt : scanner, gestion de sous-processus, configuration UUID, modules métier, IHM web et fonctionnalités distribuées ont des défauts ou restent hors du chemin d’exécution actuel.

### Priorités de travail proposées

1. Clarifier dans le moniteur la différence entre noyau arrêté et panne du transport, puis décider du comportement de reconnexion.
2. Avant de brancher le scanner ou les modules, corriger ses imports et ses appels d’API, puis vérifier séparément son exécution.
3. Corriger et documenter les gestionnaires de configuration et de sous-processus seulement dans le cadre où ils doivent réellement être utilisés.
4. Construire ensuite le service de données IHM commun, puis raccorder Rich et le serveur web comme clients indépendants.
5. Traiter les prototypes Cloudflare et CO₂ dans des chantiers distincts, avec leurs dépendances et environnements explicitement décrits.

## 7. Mise à jour de cette page

Cette page est un instantané attaché au commit indiqué en tête. Après correction, conserver ce diagnostic comme historique et créer une nouvelle page liée au nouveau commit, ou ajouter une section datée avec le SHA et la preuve de vérification. Ne pas remplacer silencieusement les constats historiques par l’état futur du code.
