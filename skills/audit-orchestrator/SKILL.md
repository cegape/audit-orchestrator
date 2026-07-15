---
name: audit-orchestrator
description: Orchestre les audits transverses Cegape et met à jour les pages Confluence à partir du code source. Déclencher dès qu'un utilisateur demande de « mettre à jour la doc stack », « lancer un audit sur tous les logiciels », « mettre à jour la page stack technique / RGAA / ANSSI », « vérifier la doc d'audit », « créer une page thématique d'audit », ou mentionne la page centrale « Audits transverses — Nos logiciels ». Lance les kits audit-stack, audit-anssi-pg078, audit-rgaa sur les logiciels Cegape (Préliq, WP+RH, G/V v5, InfoAlloc, Indeline, Vamps, BPO Line) et publie dans Confluence via un registre logiciels→dépôts→pages.
---

# audit-orchestrator — chef d'orchestre des audits transverses

## Vue d'ensemble
Ce skill lance un **audit thématique sur plusieurs logiciels en une action** et garde les **pages thématiques Confluence** (espace *Développement logiciel*) fidèles à la réalité du code. Il orchestre des **kits d'audit dédiés**, chacun autonome et réutilisable :

- [`audit-stack`](https://github.com/cegape/audit-stack) — stack technique (méthode de `/audit-stack-update`) ;
- [`audit-anssi-pg078`](https://github.com/cegape/audit-anssi-pg078) — sécurité / authentification (ANSSI-PG-078) ;
- [`audit-rgaa`](https://github.com/cegape/audit-rgaa) — accessibilité (RGAA 4.1.2).

Il apporte la brique qui leur manque : le **mapping logiciel → dépôt → page Confluence** et l'**upsert réel des pages** via le connecteur Atlassian.

## Quand l'utiliser
- Mettre à jour la page **Stack technique** après une évolution → `/audit-stack-update`.
- Vérifier sans écrire qu'une page est à jour → `/audit-page-verify <clé>`.
- Créer une nouvelle page thématique reliée à la centrale → `/audit-page-new "<titre>"`.

## Prérequis
- **Claude Code** avec le **connecteur Atlassian (MCP)** (lecture/écriture Confluence).
- Accès `git` aux dépôts audités.
- Le **registre** `data/registry.json` : fourni par le repo **privé `audit-registry`** ; à défaut, partir de `data/registry.example.json`.

## Registre (source de vérité, interne)
`data/registry.json` décrit `confluence` (cloudId, spaceKey, `centralPageId`), `software[]` (name, dir, repos[], usage, pilote) et `pages[]` (key, title, pageId, method, dimensions). **Ce fichier est interne** : il vit dans `audit-registry` (privé) et est gitignored dans ce repo public.

## Méthodologie (invariants)
1. **Lecture seule côté code** ; seule Confluence est écrite.
2. **Ne rien inventer** ; « — » si indéterminé.
3. **Préserver la structure** des pages (encarts, liens, tableaux, `<details>`).
4. **Confidentialité** : jamais recopier un secret trouvé ; signaler seulement son existence + fichier.
5. **Traçabilité** : `versionMessage` explicite ; résumé des changements en fin de run.

## Structure
```
audit-orchestrator/
├── skills/audit-orchestrator/
│   ├── SKILL.md
│   └── references/methodologie.md
├── commands/{audit-stack-update,audit-page-verify,audit-page-new}.md
└── data/registry.example.json      # format ; le vrai registry.json vient de audit-registry
```
