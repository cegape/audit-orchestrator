---
description: Crée une nouvelle page thématique d'audit transverse, reliée à la page centrale et dotée de l'encart de mise à jour self-service, puis l'enregistre dans le registre.
argument-hint: "<titre du nouveau thème — ex. \"Sécurité des dépendances\">"
allowed-tools: Read, Edit, Bash, mcp__claude_ai_Atlassian_Rovo__getConfluencePage, mcp__claude_ai_Atlassian_Rovo__createConfluencePage, mcp__claude_ai_Atlassian_Rovo__updateConfluencePage
---

Tu crées une nouvelle page thématique transverse (un thème × tous les logiciels) cohérente avec l'existant.

## 1. Charger le registre
Lis `${CLAUDE_PLUGIN_ROOT}/data/registry.json` (fourni par le repo privé `audit-registry` ; à défaut, `data/registry.example.json`) → `confluence` (cloudId, spaceKey, centralPageId) et `software[]`. Le thème demandé : `$ARGUMENTS`.

## 2. Créer la page Confluence
`createConfluencePage` (spaceId = `spaceKey`, `parentId = centralPageId`, `contentFormat: "html"`). La page DOIT contenir, dans l'ordre :
1. un encart `panel-info` : objet + lien vers la page centrale ;
2. l'encart `panel-note` **« 🔄 Comment mettre à jour cette page »** — commande de l'orchestrateur `audit-orchestrator` + prompt copiable pour claude.ai ;
3. un tableau de synthèse (une ligne par logiciel de `software[]`) ;
4. une section « Détail par logiciel » en `<details>` ;
5. une section « Voir aussi » vers les autres pages thématiques.

## 3. Relier depuis la page centrale
`getConfluencePage` (centralPageId, html), ajoute une ligne dans le tableau « Pages thématiques », republie via `updateConfluencePage`.

## 4. Enregistrer dans le registre
Ajoute une entrée dans `pages[]` du registre : `key`, `title`, `pageId`, `parentId`, `scope`, `dimensions`, `updateCommand`. Rappelle qu'il faut committer ce changement dans le repo privé `audit-registry`.

## 5. Rapport
Donne l'URL de la nouvelle page.
