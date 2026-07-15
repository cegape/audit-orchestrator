---
description: Vérifie (lecture seule) une page thématique d'audit vs. la réalité du code et produit un rapport de dérive, sans rien réécrire dans Confluence.
argument-hint: "<clé de page — ex. stack-technique>"
allowed-tools: Read, Grep, Glob, Bash, mcp__claude_ai_Atlassian_Rovo__getConfluencePage
---

Tu vérifies qu'une page thématique est toujours fidèle au code, **sans rien modifier** (ni dépôt, ni Confluence). Sortie = rapport de dérive.

## 1. Charger le registre
Lis `${CLAUDE_PLUGIN_ROOT}/data/registry.json` (fourni par le repo privé `audit-registry` ; à défaut, `data/registry.example.json`). Trouve l'entrée `pages[]` dont `key = "$ARGUMENTS"` (si vide, liste les clés disponibles et demande laquelle). Récupère `pageId`, `dimensions`, `scope`, et `software[]`.

## 2. Lire la page publiée
`getConfluencePage` (pageId, `contentFormat: "html"` ou `markdown`). Extrais l'état documenté.

## 3. Comparer au code
Pour chaque logiciel du périmètre, clone/pull puis relis les manifestes (cf. `/audit-stack-update` étape 3, méthode `audit-stack`) et déduis l'état réel. Compare champ par champ.

## 4. Rapport de dérive
Tableau **Logiciel × Dimension** listant uniquement les écarts : `documenté` → `constaté`. Ajoute : dépôts inaccessibles/manquants ; date de dernière MAJ de la page vs. aujourd'hui ; recommandation (« à jour » ou « lancer `/audit-stack-update` »).

N'écris rien dans Confluence. Ne divulgue aucun secret (existence + fichier seulement).
