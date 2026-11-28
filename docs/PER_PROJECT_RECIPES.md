# Per-Project Recipes

The agent applies only the recipe the user picked in `BOOTSTRAP.md` Phase 2, and follows its Mandatory Rule for every install and config change (what, why, where, exact command, what it pulls in, how to undo). If an upstream command has changed, follow the upstream README and tell the user what changed.

---

## 1. Product Web App -> `pbakaus/impeccable`

For Next.js, React, Tailwind, shadcn/ui product apps.

1. Install, scoped to this project:
   ```bash
   npx impeccable install --providers=claude --scope=project
   ```
   Accept the design hook. It runs a local checker (no LLM calls) on every UI file Claude edits and hands the findings back to Claude, which costs a few tokens per edit but catches design problems before they ship. On the first edit it downloads its engine into `~/.impeccable/bin/`.
2. Reload Claude Code, then run once:
   ```text
   /impeccable init
   ```
   It asks a few questions and writes `PRODUCT.md` and `.impeccable/config.json`. Let it make its own choices (including `buildPath`).
3. Turn telemetry off for the project by adding this key to `.impeccable/config.json`, keeping whatever `init` wrote:
   ```json
   "telemetry": false
   ```

**Usage:** The user says *"use impeccable"* when designing, refining, or auditing UI.

---

## 2. Landing Page / Portfolio -> `Leonxlnx/taste-skill`

1. Check requirements (read-only): Node 22+ (`node -v`) and Chrome, Edge or Chromium installed.
2. From inside the landing-page folder, install it into that project only:
   ```bash
   npx skills add [https://github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) --skill "design-taste-frontend"
   ```
   If the CLI asks, choose project scope, not global.
3. **Token warning:** the skill is heavy (about 30 KB `SKILL.md` plus 22 reference docs), and while it is in use it runs a finish gate in headless Chrome when Claude stops, with up to 10 minutes per run. Start landing-page work on a fresh 5-hour Claude Pro window.

**Usage:** The user says *"use taste skill."*

---

## 3. Product App and Landing Page in the Same Repo

Put them in separate folders so Taste Skill never loads during app work:

- `apps/web/`: run recipe 1, and open Claude Code here for app work.
- `apps/landing/`: run recipe 2, and open Claude Code here for landing-page work.

---

## 4. Backend LSPs (Project Scope)

Each plugin only launches a language server program, so that program must be installed first. The agent installs the program (after explaining it, per the Mandatory Rule). The user installs the plugin themselves inside Claude Code via `/plugin`, choosing project scope, so it only loads in repos that need it.

**Java / Spring Boot**

- Program: `jdtls` (Eclipse JDT Language Server). Run `brew info jdtls` first and tell the user what it pulls in (it needs a Java runtime).
  ```bash
  brew install jdtls
  ```
  Undo: `brew uninstall jdtls`.
- Plugin: `jdtls-lsp@claude-plugins-official`

**Go**

- Program: `gopls` (the official Go language server). Run `brew info gopls` first and tell the user what it pulls in.
  ```bash
  brew install gopls
  ```
  Undo: `brew uninstall gopls`.
- Plugin: `gopls-lsp@claude-plugins-official`

The agent does not run `/plugin` from a shell.
