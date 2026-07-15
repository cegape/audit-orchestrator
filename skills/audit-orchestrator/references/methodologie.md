# Méthodologie — audit-orchestrator

## Où lire la stack, par type de projet
Repères de localisation (accélérateurs, pas des règles absolues). Pour le détail, voir le kit [`audit-stack`](https://github.com/cegape/audit-stack).

- **Java / Spring / Grails / Struts** : `pom.xml`, `build.gradle`, `settings.gradle`, `gradle.properties`, `libs.versions.toml`, `gradle-wrapper.properties`, `web.xml`, `application.yml`/`application.properties`, `struts.xml`, `hibernate*.cfg.xml`, `db/migration` (Flyway) / changelogs Liquibase.
- **Node / Angular / Vue / Express** : `package.json`, `angular.json`, `tsconfig.json`, `vite.config.*`, lockfile.
- **Python / FastAPI / Flask / Django** : `requirements.txt`, `pyproject.toml`, `Dockerfile`.
- **Conteneurisation / déploiement** : `Dockerfile`, `docker-compose*.yml`, `.gitlab-ci.yml`, `.github/workflows/`, manifests Kubernetes, `renovate.json`.
- **Indice projet** : un `CLAUDE.md` en racine résume souvent la stack.

## Dimensions du tableau « Stack technique »
Pour chaque logiciel : **Langages** (+ versions) · **Backend / framework** · **Frontend** · **Build & deps** · **Persistance** (SGBD + ORM + migrations) · **Déploiement** (conteneur, CI, runtime) · **Tests**. Plus le bloc **Essentiel** : langage back · framework back · framework front · packaging (WAR/JAR) · JVM (OpenJDK vs OracleJDK) · Tomcat · BDD.

## Cotation
- Citer les versions explicites ; ne jamais extrapoler (« — » si inconnu).
- Distinguer socle **moderne** vs **historique** quand c'est marquant.
- Marquer le périmètre partiel quand un logiciel a plusieurs dépôts non tous couverts.

## Format des pages (rappel)
Chaque page thématique conserve : encart `panel-info` (objet + lien page centrale), encart `panel-note` « 🔄 Comment mettre à jour cette page », tableau de synthèse, section détail en `<details>`, section « Voir aussi » vers les autres pages thématiques. Écriture via MCP Atlassian en `contentFormat: "html"`.

## Vocabulaire de statuts (pastilles ADF Confluence)
`<span data-type="status" data-color="…">` : `green` (à jour / conforme / nouveau), `yellow` (partiel), `red` (non conforme), `blue` (info / commercial), `purple` (interne), `neutral` (à venir / N/A). Cohérent avec [`audit-anssi-pg078`](https://github.com/cegape/audit-anssi-pg078).
