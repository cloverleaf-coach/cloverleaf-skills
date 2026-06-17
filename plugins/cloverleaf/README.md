# Cloverleaf plugin

Your personality-aware coach inside the flow of work.

This plugin bundles Cloverleaf's coaching skills. Each skill leans on the
**Cloverleaf MCP** to pull real personality profiles and interpersonal
dynamics, render them inline, and close on a concrete move. The skills are
model-invoked — Claude reaches for them automatically when you're working a
real people moment — and degrade gracefully when the MCP isn't connected.

## Skills in this plugin

| Skill        | Invoked as            | What it does                                                                                 |
| :----------- | :-------------------- | :------------------------------------------------------------------------------------------- |
| `cloverleaf` | `/cloverleaf:cloverleaf` | Coaching read + hard-conversation prep/debrief. 1:1 prep, feedback, decoding friction, landing a message, rehearsing or repairing a charged conversation. |

New Cloverleaf skills drop into `skills/<name>/SKILL.md` and ship with the
next version bump of this plugin.

## Connect the Cloverleaf MCP (recommended)

The skills work without it, but they're sharper when Claude can read live
Cloverleaf data. Add the Cloverleaf MCP server to your Claude Code / Cowork
configuration, then the skills will resolve profiles and dynamics for the
people you name.

## Layout

```
cloverleaf/
├── .claude-plugin/
│   └── plugin.json              # plugin manifest (name, version, author)
└── skills/
    └── cloverleaf/
        ├── SKILL.md             # the coach skill
        └── references/          # progressive-disclosure detail loaded on demand
            ├── coaching-moments.md
            └── hard-conversations.md
```

## Versioning

The plugin version lives in `plugin.json` only. Bump it on every release so
installed users receive the update; if it's left unchanged, Claude Code keeps
the cached copy. (Do not also set `version` in the marketplace entry — the
`plugin.json` value silently wins.)
