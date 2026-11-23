# MasterStruct et contrats de données

> **État du code au 20 novembre 2026 — branche dev, commit 4fac4f0a58808ede9b4abcea28888bb34ba5650e.** Ce chapitre décrit le paquet `src/masterstruct`. Il faut distinguer ses intentions documentées de ses objets Python effectivement définis.

## Ce que le dépôt contient aujourd’hui

Plusieurs fichiers de MasterStruct sont principalement des docstrings qui expliquent des structures à venir. Une docstring qui décrit une dataclass ne crée pas cette dataclass : ces fichiers n’exposent pas encore les classes, enums, champs ou méthodes annoncés dans le texte. Les répertoires `core`, `enums` et `schemas` ont des `__init__.py` vides ou squelettiques; le noyau courant n’importe pas ces contrats pour valider son bus ou son registre.

| Fichier | Intention indiquée dans le fichier | Fonctionnalité réellement disponible |
|---|---|---|
| `version.py` | Centraliser versions de schémas et compatibilité. | Docstring; pas de constante de version définie. |
| `core/intent.py` | Représenter le quoi/pourquoi d’une demande : catégorie, contraintes, priorités. | Docstring; pas de type Intent défini. |
| `core/prompt.py` | Structure sérialisable PromptIn : texte, pièces jointes, métadonnées. | Docstring; pas de type PromptIn défini. |
| `core/result.py` | Paquet KernelResultPackage avec texte, résultats enfants, artefacts et métriques. | Docstring; pas de type de résultat défini. |
| `enums/categories.py` | Catégories de requête pour routage, scoring et mémoire. | Docstring; pas d’énumération Python définie. |
| `enums/roles.py` | Rôles réseau GENESIS, WITNESS et PEER. | Docstring; pas d’énumération ou de contrôle de permission. |
| `schemas/events.py` | Format d’événement d’event-sourcing avec id, date, job, type, payload, version et signature éventuelle. | Docstring; pas de schéma d’événement Python effectif. |
| `schemas/knowledge.py` et `schemas/policy.py` | Contrats Knowledge et Policy selon le plan. | Présence à confirmer à chaque révision du dépôt; aucun branchement au bus actuel n’est établi. |

Les dossiers `masterstruct` sont donc une **spécification préparatoire**, pas encore une bibliothèque de contrats utilisée au runtime. Le nom `MASTERSTRUCT_WORKSPACE` dans le code des chemins est également un héritage de nommage; il ne démontre pas que les structures sont déjà consommées.

## Conséquence pour l’application et le transport

Aujourd’hui, le message du KernelBus est un dictionnaire Python normalisé avec quelques champs par défaut. Il n’est pas vérifié contre `Intent`, `PromptIn`, `KernelResultPackage` ou `EventName`. Le contrat de module sous `mastermodule/contrat/` est un document séparé et lui non plus n’est pas validé par l’exécution.

Il ne faut donc pas encore utiliser les termes « event-sourcing », « paquet de résultat canonique », « rôles réseau appliqués » ou « version de schéma compatible » comme description du runtime actuel. Ce sont des objectifs nommés dans les commentaires/docstrings.

## Travail nécessaire avant de traiter ces fichiers comme une API

1. Définir les classes et champs réellement sérialisables; choisir les règles de valeurs obligatoires et optionnelles.
2. Ajouter une version de schéma effective et une stratégie de compatibilité.
3. Valider les messages entrants/sortants au point d’entrée IPC et au KernelBus.
4. Définir la représentation des erreurs et la taille maximale des payloads.
5. Relier les types d’intention et de résultat aux services métier sans faire dépendre MasterLib de ReineRouge.
6. Distinguer les événements persistés (historique) des messages de commande et des instantanés d’état.
7. Couvrir les migrations de schémas avant de persister des données durables.

Cette liste est une proposition de passage des notes à une API. Elle ne décrit pas un travail déjà réalisé.

[KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC) · [Gestion des erreurs](https://github.com/Poparnassus30/MasterLib/wiki/16%29-Gestion-des-erreurs) · [Registre](https://github.com/Poparnassus30/MasterLib/wiki/3%29-Registre) · [Modules et extensions](https://github.com/Poparnassus30/MasterLib/wiki/8%29-Modules-et-extensions) · [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique)
