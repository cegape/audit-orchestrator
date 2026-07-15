# audit-orchestrator — orchestrateur d'audits transverses (CEGAPE)

Plugin Claude Code qui **lance un audit thématique sur plusieurs logiciels en une action** et **vérifie / met à jour les pages Confluence** correspondantes. C'est le **chef d'orchestre** d'une famille de kits d'audit dédiés.

N'importe qui dans l'organisation ayant accès à Claude peut ainsi garder les pages d'audit à jour, sans expertise particulière.

> 📘 **Point d'entrée Confluence** : [Audits transverses — Nos logiciels (page centrale)](https://cegape.atlassian.net/wiki/spaces/DL/pages/1027702794/Audits+transverses+Nos+logiciels+page+centrale).

## Famille d'outils

Chaque **thème** est un kit d'audit autonome (utilisable seul) ET un **add-on** de cet orchestrateur :

| Kit | Thème | Repo |
| --- | --- | --- |
| `audit-stack` | Stack technique | [github.com/cegape/audit-stack](https://github.com/cegape/audit-stack) |
| `audit-anssi-pg078` | Sécurité / authentification (ANSSI-PG-078) | [github.com/cegape/audit-anssi-pg078](https://github.com/cegape/audit-anssi-pg078) |
| `audit-rgaa` | Accessibilité (RGAA 4.1.2) | [github.com/cegape/audit-rgaa](https://github.com/cegape/audit-rgaa) |

`audit-orchestrator` apporte ce que ces kits (génériques, mono-projet) n'ont pas : le **mapping logiciel → dépôt → page Confluence** et l'**upsert réel des pages** via le connecteur Atlassian.

## Public vs privé

- **Ce repo (`audit-orchestrator`) est public** : il ne contient que le moteur générique (commandes, skill, gabarits) — **aucune donnée interne**.
- Le **registre** (mapping logiciels → dépôts → pages, noms de pilotes…) est **interne** et vit dans le repo **privé [`audit-registry`](https://github.com/cegape/audit-registry)**.

Un fichier `data/registry.example.json` documente le format. Le vrai `data/registry.json` est **gitignored** ici : chacun le récupère depuis `audit-registry`.

## Installation (Claude Code)

```bash
/plugin marketplace add https://github.com/cegape/audit-orchestrator
/plugin install audit-orchestrator
```

Puis fournir le registre : copier `data/registry.example.json` vers `data/registry.json` et le remplir, **ou** récupérer le registre réel depuis le repo privé `audit-registry`.

Prérequis : connecteur **Atlassian (MCP)** activé ; accès `git` aux dépôts audités.

## Commandes

| Commande | Rôle |
| --- | --- |
| `/audit-stack-update [logiciel\|all]` | Clone/actualise les dépôts, ré-analyse la stack (méthode `audit-stack`), réécrit la page **Stack technique**. |
| `/audit-page-verify <clé>` | Vérifie (lecture seule) une page vs. le code et produit un **rapport de dérive**. |
| `/audit-page-new "<titre>"` | Crée une **nouvelle page thématique** reliée à la page centrale, et l'enregistre dans le registre. |

Le skill `audit-orchestrator` permet aussi l'invocation en **langage naturel**.

## Licence & mainteneur

MIT — voir [`LICENSE`](./LICENSE). Mainteneur : Karim Cassam Chenaï — <karim.cassam@cegape.fr>.
