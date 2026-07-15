---
description: Met à jour la page Confluence « Stack technique de chaque logiciel » à partir du code source des dépôts (clone/pull, analyse via audit-stack, réécriture via MCP Atlassian).
argument-hint: "[nom du logiciel ou 'all' — défaut : all]"
allowed-tools: Read, Grep, Glob, Bash, mcp__claude_ai_Atlassian_Rovo__getConfluencePage, mcp__claude_ai_Atlassian_Rovo__updateConfluencePage
---

Tu mets à jour la page thématique **Stack technique** dans Confluence à partir de la réalité du code. Travail **défensif, non destructif** : tu ne modifies aucun dépôt applicatif, tu n'écris que dans Confluence.

## 1. Charger le registre
Lis `${CLAUDE_PLUGIN_ROOT}/data/registry.json` (fourni par le repo privé `audit-registry` ; à défaut, partir de `data/registry.example.json`). Récupère :
- `confluence.cloudId`, `confluence.spaceKey` ;
- l'entrée `pages[]` dont `key = "stack-technique"` → `pageId`, `dimensions` ;
- la liste `software[]` (chaque logiciel : `name`, `dir`, `repos[]`, `usage`, éventuel `reposIncomplets`).

Portée : `$ARGUMENTS` (vide ou `all` → tous les logiciels ; sinon filtre sur le `name` demandé).

## 2. Récupérer / actualiser les dépôts
Pour chaque logiciel retenu, clone (`--depth 1`) ou `git -C <dir> pull` chaque URL de `repos[]`. GitLab en HTTPS (credential helper), GitHub en SSH. Signale tout dépôt inaccessible sans t'arrêter.

## 3. Analyser la stack (lecture seule)
Applique la méthode du kit [`audit-stack`](https://github.com/cegape/audit-stack) : lire les manifestes/config (`pom.xml`, `build.gradle`, `package.json`, `requirements.txt`, `Dockerfile`, `docker-compose*`, `application.yml`, `CLAUDE.md`…) et déduire chaque dimension (`Langages`, `Backend / framework`, `Frontend`, `Build & deps`, `Persistance`, `Déploiement`, `Tests`) + le bloc **Essentiel** (langage back, framework back, framework front, packaging WAR/JAR, JVM OpenJDK/OracleJDK, Tomcat, BDD). Cite les versions ; « — » si indéterminé. Conserve la mention de périmètre pour un logiciel `reposIncomplets`.

## 4. Réécrire la page Confluence
- `getConfluencePage` (pageId, `contentFormat: "html"`).
- **Conserve** : encart d'info, encart `panel-note` de mise à jour, lien page centrale, structure (Essentiel → Synthèse → observation → Détail en `<details>` → Voir aussi).
- Mets à jour les tableaux et sections + la date « mis à jour le <time datetime="AAAA-MM-JJ"> ».
- `updateConfluencePage` (`contentFormat: "html"`, `versionMessage` explicite).

## 5. Rapport final
Résume les **changements** détectés depuis la version précédente. Ne divulgue aucun secret : signale seulement « secret potentiellement committé dans <fichier> ».
