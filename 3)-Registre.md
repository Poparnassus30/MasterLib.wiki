# Registre local

> **État du code au 20 novembre 2026 — branche dev, commit de référence 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Cette page décrit le registre réellement codé dans `src/masterkernel/system/system_registre.py`. Le registre distribué/blockchain annoncé dans certaines pages du README n’existe pas encore.

## Rôle et source de vérité actuelle

Le registre est un objet Python en mémoire, créé par `System` au démarrage. Il suit les composants de l’instance : système, noyau, configuration, threads, sous-processus, modules, jobs et réseaux. Il expose leurs états et leurs relations aux autres composants.

Au cours de l’exécution, le noyau interroge ce registre local. Le transport IPC permet à une commande extérieure de demander un instantané. À l’arrêt, le registre est sérialisé en JSON sous le répertoire de données de l’instance. Ce fichier est une **persistance de fin d’exécution**, pas la base consultée directement par Rich pendant que le noyau tourne.

Le dossier `data/registry/` peut donc être vide avant le premier arrêt propre. Le répertoire est créé par la construction des chemins; le JSON n’est écrit que lorsque le code d’arrêt appelle la sauvegarde du registre. Un arrêt brutal peut ne pas produire cette sauvegarde.

## Modèle des entrées

| Type Python | Rôle / données principales |
|---|---|
| `RegistreEntry` | Base : UUID, nom, type, métadonnées, horodatages, relations, état désiré, état observé, politique de redémarrage et dernière erreur. |
| `SystemEntry` | Entrée représentant l’instance système. |
| `KernelEntry` | PID et état du processus noyau. |
| `ConfigEntry` | État du chargement et de la surveillance de la configuration. |
| `ThreadEntry` | Nom, identifiant de thread, état, battement de vie. |
| `SubprocessEntry` | Sous-processus et informations de PID/état. |
| `ModuleEntry` | Module, état et métadonnées. |
| `JobEntry` | Job suivi par le registre. |
| `NetworkEntry` | Nœud ou objet réseau. |

Les états observés sont `STARTING`, `RUNNING`, `STOPPING`, `STOPPED` et `CRASHED`. L’état souhaité est `RUNNING` ou `STOPPED`. Les politiques de redémarrage sont `NEVER`, `ON_FAILURE` et `ALWAYS`. Leur présence dans le modèle ne signifie pas qu’un superviseur de redémarrage complet les applique déjà.

## Méthodes de RegistreEntry

| Méthode | Fonctionnement |
|---|---|
| `maj_timestamp()` | Actualise l’horodatage générique de l’entrée. |
| `ajouter_relation(id)` | Ajoute un identifiant de relation s’il n’est pas déjà présent. |
| `lier(autre)` | Relie l’entrée à une autre entrée au moyen de leurs identifiants. |
| `est_actif()` | Déduit l’activité de l’état courant; conserve aussi un repli sur l’ancienne métadonnée `meta`. |
| `touch()` | Actualise la date de dernière modification. |
| `set_desired(state)` | Change l’état souhaité et actualise l’entrée. |
| `set_state(state, error=None)` | Change l’état observé et, si fourni, mémorise une erreur. Une transition sans erreur ne vide pas nécessairement l’ancienne erreur. |
| `to_dict()` | Produit la représentation sérialisable de l’entrée et de ses champs connus. |

Les entrées spécialisées ajoutent leurs champs puis leur propre représentation `to_dict()`. `SubprocessEntry.est_actif()` se fonde notamment sur les anciens indicateurs numériques `en_ligne` et `demarrage`; `ThreadEntry.actif` est un alias du statut. `ModuleEntry` initialise le statut du module à `unknown` dans ses métadonnées.

## ManagerRegistre

`ManagerRegistre` possède la collection locale et fournit les opérations de création, recherche, relation, projection et sauvegarde.

| Méthode | Fonctionnement / remarque |
|---|---|
| `creer_subprocess(...)` | Construit une entrée de sous-processus. |
| `ajouter(entree)` | Ajoute l’entrée, lui attribue son identifiant de nœud si nécessaire et tente les liens automatiques. |
| `supprimer(id_ou_nom)` | Retire une entrée et nettoie les relations par identifiant. Le chemin de suppression par nom peut laisser des relations pendantes, car les relations stockent des identifiants. |
| `modifier(...)` | Modifie les attributs autorisés puis actualise l’horodatage générique; ne met pas nécessairement à jour `updated_at`. |
| `get_by_id(id)` | Recherche une entrée par UUID. |
| `get_by_name(nom)` | Recherche une entrée par nom. Sa signature ne reçoit pas `type_objet`; un ancien appel lui passant ce paramètre provoque un `TypeError`. |
| `get_by_type(type)` | Renvoie les entrées du type demandé. |
| `get_modifies_depuis(date)` | Filtre les entrées modifiées depuis un instant donné. |
| `get_relations(id)` | Résout les relations enregistrées pour une entrée. |
| `get_etat_registre()` | Construit une projection simplifiée destinée à l’affichage; ce n’est pas la collection complète ni le JSON brut. La projection est mise en cache. |
| `tous()` | Renvoie les entrées actuellement suivies. |
| `mettre_a_jour_meta(...)` | Met à jour les métadonnées d’une entrée. |
| `to_dict()` | Convertit le registre entier en dictionnaire. |
| `lier(a, b)` | Crée une relation symétrique entre deux entrées. |
| `lier_automatiquement(entree)` | Tente des relations à partir de noms égaux ou de préfixes communs; cette heuristique peut créer de faux liens. |
| `to_json()` | Sérialise le registre. Les entrées qui ne peuvent pas être sérialisées sont ignorées après journalisation. |
| `sauvegarder_json(chemin)` | Écrit la sérialisation sur disque. |

## Cycle des données

1. `System.__init__` construit le registre et y ajoute les entrées initiales système, noyau et configuration.
2. Les gestionnaires de threads/services mettent à jour les entrées au fur et à mesure de leur activité.
3. Le gestionnaire du KernelBus répond à `registry.snapshot` avec la projection du registre.
4. Le client Rich demande ce snapshot au noyau via IPC et le transforme en tableau.
5. À l’arrêt normal, le noyau appelle la sauvegarde JSON dans le chemin de registre de l’instance.

## Ce que le registre n’est pas encore

- Ce n’est pas un registre partagé entre plusieurs instances ou machines.
- Ce n’est pas une base blockchain et il n’y a ni validation distribuée ni consensus.
- Le JSON de fin d’exécution n’est pas l’autorité de lecture du moniteur vivant.
- Les états désirés et les politiques de redémarrage sont des champs de modèle; leur application globale n’est pas garantie.
- Les relations automatiques sont une heuristique, pas un graphe métier validé.

[Architecture générale](1)-Architecture-générale) · [KernelBus et transport IPC](4)-KernelBus-et-transport-IPC) · [IHM](5)-IHM) · [Chemins et fichiers de données](6)-Chemins-et-fichiers-de-données) · [Problèmes connus et dette technique](9)-Problèmes-connus-et-dette-technique)
