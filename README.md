# software-design

Opinionated, entity-driven software design principles for Claude Code. The skill biases Claude's design choices toward small entities, composition over abstraction, and self-documenting folder structure — and calls out which principle is being applied inline.

## Install

In Claude Code:

```
/plugin marketplace add huttarichard/software-design
/plugin install software-design
```

That's it. The skill auto-triggers on design questions — "how should I structure X", "what should I call this", "is this the right abstraction", route/package design, refactor decisions, etc.

## What it does

When Claude is designing or reviewing code, it applies these principles and tags each one inline:

> Drop the `ExchangePair` type. Put it in package `exchange` as `Pair`. `(principle: namespace-over-prefix — multi-word type means bad namespace or bad name)`

Full principles are in [`skills/software-design/SKILL.md`](skills/software-design/SKILL.md).

## Uninstall

```
/plugin uninstall software-design
/plugin marketplace remove software-design
```

## Layout

```
software-design/
├── .claude-plugin/
│   ├── marketplace.json   # marketplace manifest (this repo = a 1-plugin marketplace)
│   └── plugin.json        # plugin manifest
└── skills/
    └── software-design/
        └── SKILL.md       # the skill itself
```
