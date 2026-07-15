# Contribuer à audit-orchestrator

## Règle de confidentialité (impérative)
Ce dépôt est **public** et ne doit contenir **que le moteur générique** (commandes, skill, gabarits, `registry.example.json`). Il ne doit **jamais** contenir de données internes : noms de produits, URLs de dépôts privés, IDs de pages Confluence, noms de pilotes, secrets, extraits `fichier:ligne` de code réel, ni résultats d'audit.

Le **registre réel** (`data/registry.json`) vit dans le repo **privé `audit-registry`** et est **gitignored** ici. Les résultats d'audit vivent dans **Confluence**.

Quand une commande détecte un secret committé dans un dépôt audité, elle en signale seulement l'existence et le fichier — jamais la valeur.

## Portée du dépôt
- `commands/` : slash-commands Claude Code (lecture du code + écriture Confluence via MCP Atlassian).
- `skills/audit-orchestrator/` : skill (invocation en langage naturel) + `references/methodologie.md`.
- `data/registry.example.json` : format du registre (générique).

## Add-ons thématiques
L'orchestrateur s'appuie sur des kits dédiés, publics et génériques : `audit-stack`, `audit-anssi-pg078`, `audit-rgaa`. Chacun est utilisable seul et compatible avec l'orchestrateur.

## Style
- Tout en **français**. Markdown soigné.
- Scripts éventuels : **Python 3 stdlib uniquement** (conventions communes à la famille `audit-*`).
