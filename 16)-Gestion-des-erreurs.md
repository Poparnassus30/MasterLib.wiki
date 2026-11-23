# 16) Gestion des erreurs

> **Proposition d’architecture au 23 novembre 2026.** Point de départ observé dans la branche `dev`, commit `8eb546a55ad05c99019c2800753e8f045b625283`. Cette page décrit le contrat visé; elle ne signifie pas que le gestionnaire ou les codes standardisés sont déjà implémentés.

## Objectif

MasterLib possède déjà un logger commun configuré par `System`, mais les erreurs qui traversent les composants n’ont pas encore de représentation stable. Le KernelBus et l’IPC peuvent renvoyer du texte libre; un autre composant ne peut pas toujours reconnaître le type d’erreur, décider s’il peut réessayer ou relier l’erreur à une requête.

L’objectif est de fixer une forme unique pour les erreurs avant d’ajouter ServiceIhm, la blockchain ou d’autres modules. Chaque branche garde ses propres règles métier et ses propres codes; la forme, le nommage et le chemin de traitement restent communs.

## État actuel du code

- `System.setup_logger()` configure le logger de l’application et le fichier de sortie.
- `KernelBus.handle()` journalise les exceptions d’un handler, puis renvoie le texte de l’exception dans la réponse.
- Dans le commit de référence, `TransportIpc` est encore un transport historique à socket Unix avec des réponses textuelles; il n’est pas raccordé au `KernelBus` dans le chemin de démarrage.
- `MasterStruct` contient des emplacements de contrats et de schémas, mais le KernelBus ne valide pas ses messages avec un contrat d’erreur commun.
- Aucun catalogue de codes MasterLib n’est encore appliqué aux erreurs du runtime.

Les logs sont donc centralisés en partie; le format des erreurs, lui, ne l’est pas encore.

## Architecture cible proposée

| Élément | Responsabilité proposée |
|---|---|
| `MasterStruct` | Définir l’enveloppe de données commune et sa version |
| `MasterService` | Fournir les exceptions typées et le gestionnaire local de signalement |
| `System` | Construire le logger puis initialiser le gestionnaire avec ce logger |
| KernelBus et transports | Convertir les erreurs aux frontières de communication et transmettre l’enveloppe commune |
| ServiceIhm | Présenter un message adapté au destinataire et à son niveau d’accès |

Le gestionnaire est une capacité locale de MasterLib, exposée par `System` (par exemple `system.errors`). Il n’a pas besoin d’être un processus séparé ou un service réseau. Une centralisation distribuée pourra être ajoutée si plusieurs instances doivent ensuite agréger leurs erreurs.

```mermaid
flowchart TD
    A[Composant MasterLib] --> B[Contrat erreur MasterStruct]
    B --> C[Gestionnaire MasterService]
    C --> D[Logger fourni par System]
    B --> E[KernelBus ou transport]
    E --> F[ServiceIhm ou autre nœud]
```

## Enveloppe d’erreur commune

Chaque erreur transmise dans l’écosystème suit le même format. Les champs proposés pour la version 1 sont :

| Champ | Présence | Sens |
|---|---|---|
| `schema_version` | Obligatoire | Version du format de l’enveloppe |
| `error_id` | Obligatoire | Identifiant unique de cette occurrence |
| `code` | Obligatoire | Code stable de la condition détectée |
| `severity` | Obligatoire | `warning`, `error` ou `critical` |
| `message` | Obligatoire | Résumé lisible et sûr pour le destinataire |
| `component` | Obligatoire | Composant qui a détecté ou converti l’erreur |
| `operation` | Facultatif | Opération concernée, si elle est connue |
| `occurred_at` | Obligatoire | Date UTC au format ISO 8601 |
| `correlation_id` | Obligatoire, nullable | ID de requête ou de job; `null` s’il n’existe pas |
| `retryable` | Obligatoire | Indique si une nouvelle tentative est pertinente |
| `context` | Obligatoire | Objet de diagnostic sûr, vide si rien n’est utile |

Exemple :

~~~json
{
  "schema_version": 1,
  "error_id": "550e8400-e29b-41d4-a716-446655440000",
  "code": "MLIB.TRANSPORT.IPC.AUTHENTICATION_FAILED",
  "severity": "error",
  "message": "Authentification IPC refusée",
  "component": "masterservice.transport.ipc",
  "operation": "handle_client",
  "occurred_at": "2026-11-23T14:00:00Z",
  "correlation_id": null,
  "retryable": false,
  "context": {}
}
~~~

La trace Python, les secrets, les jetons et les détails internes d’authentification restent dans le journal technique. Ils ne sont pas renvoyés par défaut à un client IPC ou à ServiceIhm. Le gestionnaire journalise l’exception d’origine avec la trace, puis l’enveloppe expose uniquement les éléments nécessaires au traitement.

## Convention de codes

Format proposé : `MLIB.<DOMAINE>.<SOUS_DOMAINE>.<NOM_ERREUR>`, avec des segments en majuscules. Par exemple :

- `MLIB.KERNEL.BUS.NO_HANDLER`
- `MLIB.TRANSPORT.IPC.AUTHENTICATION_FAILED`
- `MLIB.BLOCKCHAIN.BLOCK.HASH_INVALID`

Un code représente une condition, pas un message ni un numéro de ligne. Le message peut être reformulé sans changer le code. Un code publié ne doit jamais être réutilisé pour une autre condition. La nomenclature suit les domaines fonctionnels : elle ne dépend pas du chemin Python, ce qui permet de déplacer une implémentation sans casser les intégrations.

Les exceptions inattendues utilisent un code de repli tel que `MLIB.INTERNAL.UNHANDLED_EXCEPTION`, avec une trace complète dans les logs. On ne crée pas un code de catalogue pour chaque bogue de programmation.

## Espaces de codes prévus

Les domaines ci-dessous couvrent l’architecture présente dans `src/`, y compris les composants non raccordés ou encore squelettiques. Leur présence dans cette liste réserve un espace de nommage; elle ne déclare pas que ces capacités sont opérationnelles ni qu’elles possèdent déjà des codes concrets.

- **Démarrage et contrats :** `MLIB.BOOT.*`, `MLIB.STRUCT.*`
- **Kernel :** `MLIB.KERNEL.RUNTIME.*`, `MLIB.KERNEL.SYSTEM.*`, `MLIB.KERNEL.BUS.*`, `MLIB.KERNEL.IHM.*`, `MLIB.KERNEL.JOBS.*`, `MLIB.KERNEL.MODULES.*`, `MLIB.KERNEL.SERVICES.*`
- **Transport :** `MLIB.TRANSPORT.IPC.*`
- **Services et infrastructure :** `MLIB.SERVICE.FRAMEWORK.*`, `MLIB.NETWORK.LAN.*`, `MLIB.NETWORK.DHT.*`, `MLIB.NODE.*`, `MLIB.STORAGE.*`, `MLIB.TOOLS.*`, `MLIB.SECURITY.*`, `MLIB.VISION.*`
- **Blockchain :** `MLIB.BLOCKCHAIN.*`, même si son implémentation reste aujourd’hui un emplacement de stockage non raccordé
- **Modules :** `MLIB.MODULE.CLOUDFLARE.*`, `MLIB.MODULE.CO2.*`, `MLIB.MODULE.BITTENSOR.*`, `MLIB.MODULE.AUDIT.*`, `MLIB.MODULE.IA.*`, `MLIB.MODULE.REINEROUGE.*`

Les codes détaillés ne sont ajoutés qu’à partir d’une condition réelle, avec sa gravité, sa politique de reprise et son comportement aux frontières.

## Chemin de traitement

1. Un composant lève une exception MasterLib typée, ou transmet une exception technique avec sa cause.
2. Le gestionnaire commun ajoute le contexte disponible et journalise l’erreur via le logger de `System`.
3. À une frontière comme KernelBus ou IPC, l’erreur est convertie en enveloppe conforme à `MasterStruct`.
4. Le destinataire choisit une action : afficher un message, relancer l’opération, mettre à jour le registre ou interrompre le traitement.

Les appels locaux ne passent pas par le réseau pour consigner une erreur. Les services métier restent responsables de leurs décisions de reprise et de leurs règles spécifiques.

## Mise en place progressive

1. Valider l’enveloppe, les niveaux et la convention de code.
2. Définir le contrat d’erreur dans `MasterStruct` et les exceptions/outil de signalement dans `MasterService`.
3. Initialiser le gestionnaire depuis `System` après la configuration du logger.
4. Adapter KernelBus et IPC pour produire des réponses structurées.
5. Migrer les erreurs historiques progressivement, puis raccorder ServiceIhm et la blockchain au même contrat.

Les manifestations existantes peuvent d’abord être converties aux frontières, ce qui évite une réécriture générale avant leur migration interne.

[KernelBus et transport IPC](https://github.com/Poparnassus30/MasterLib/wiki/4%29-KernelBus-et-transport-IPC) · [Système et gestionnaires](https://github.com/Poparnassus30/MasterLib/wiki/11%29-Syst%C3%A8me,-configuration-et-gestionnaires) · [MasterStruct et contrats de données](https://github.com/Poparnassus30/MasterLib/wiki/12%29-MasterStruct-et-contrats-de-donn%C3%A9es) · [Problèmes connus et dette technique](https://github.com/Poparnassus30/MasterLib/wiki/9%29-Probl%C3%A8mes-connus-et-dette-technique)
