# adis-claude

A minimal bootstrap repo for Claude Code on the $20 Pro plan. It contains no custom AI-written rules and no copies of third-party files: the global `CLAUDE.md` is fetched live from Karpathy's upstream repo, and everything else comes from maintained upstream tools (official LSP plugins, Context7, Impeccable, Taste Skill). The same prompt works on a fresh Mac and when starting a new project.

## One prompt for a fresh laptop or a new project

Paste this to Claude Code:

```text
Read https://github.com/adivishnu-a/adis-claude (or ~/.adis-claude if already cloned), follow BOOTSTRAP.md in full, check my global setup first, then tailor this project by asking me and confirming before every step.
```

## What's here

- [`BOOTSTRAP.md`](BOOTSTRAP.md): the interactive runbook. Phase 1 checks and sets up global config (skipped if already done). Phase 2 tailors the current project.
- [`docs/PER_PROJECT_RECIPES.md`](docs/PER_PROJECT_RECIPES.md): per-project recipes for Impeccable, Taste Skill, running both in one repo, and Java/Go LSPs.
