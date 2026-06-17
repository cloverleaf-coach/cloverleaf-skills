# cloverleaf-skills

A Claude Code / Claude Cowork **plugin marketplace** for Cloverleaf's agent
skills — personality-aware coaching that leverages the Cloverleaf MCP.

This repository is itself the marketplace catalog. Point Claude at it once and
install any Cloverleaf plugin from it.

## Install

In Claude Code or Claude Cowork:

```shell
# 1. Add this repo as a marketplace (once)
/plugin marketplace add cloverleaf-coach/cloverleaf-skills

# 2. Install the Cloverleaf plugin
/plugin install cloverleaf@cloverleaf-skills
```

> You can also add it from the git URL
> (`/plugin marketplace add https://github.com/cloverleaf-coach/cloverleaf-skills.git`)
> or, for local testing, a path (`/plugin marketplace add ./`).
> Relative `source` paths only resolve when the marketplace is added via git or
> a local path — not when added from a direct URL to `marketplace.json`.

Refresh later with `/plugin marketplace update cloverleaf-skills`.

## What's in the marketplace

| Plugin       | Description                                                                          |
| :----------- | :----------------------------------------------------------------------------------- |
| `cloverleaf` | Personality-aware coach: 1:1 prep, feedback, decoding friction, landing tough messages, rehearsing or repairing hard conversations. Bundles all Cloverleaf coaching skills. |

## Repository layout

```
cloverleaf-skills/
├── .claude-plugin/
│   └── marketplace.json          # the marketplace catalog (lists plugins below)
├── plugins/
│   └── cloverleaf/               # one installable plugin (bundles 1+ skills)
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/
│       │   └── cloverleaf/
│       │       ├── SKILL.md
│       │       └── references/
│       └── README.md
└── README.md
```

Each plugin in `marketplace.json` points at its directory with a relative
`source` (e.g. `"source": "./plugins/cloverleaf"`), resolved from the
repository root.

## Adding a new skill

Two paths, depending on how you want it distributed:

- **Add to the existing plugin** (ships with the `cloverleaf` plugin, installed
  together): create `plugins/cloverleaf/skills/<new-skill>/SKILL.md`, then bump
  `version` in `plugins/cloverleaf/.claude-plugin/plugin.json`.
- **Ship as a separate, independently-installable plugin**: create
  `plugins/<new-plugin>/` with its own `.claude-plugin/plugin.json` and
  `skills/`, then add an entry to the `plugins` array in
  `.claude-plugin/marketplace.json`.

## Validate before publishing

```shell
claude plugin validate .                       # checks marketplace.json
claude plugin validate ./plugins/cloverleaf    # checks the plugin + skill frontmatter
```

## Develop / test locally

Load the plugin directly without installing from the marketplace:

```shell
claude --plugin-dir ./plugins/cloverleaf
```

Run `/reload-plugins` after edits to pick up changes without restarting.
