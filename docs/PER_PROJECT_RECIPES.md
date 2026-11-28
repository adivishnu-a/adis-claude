# Per-Project Recipes

Agent C applies only the recipe Adi picked in `BOOTSTRAP.md` Phase 2, and confirms with Adi before every command and every config file. If an upstream command has changed, follow the upstream README and tell Adi what changed.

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

**Usage:** Adi says *"use impeccable"* when designing, refining, or auditing UI.

---

## 2. Landing Page / Portfolio -> `Leonxlnx/taste-skill`

1. Check requirements (read-only): Node 22+ (`node -v`) and Chrome, Edge or Chromium installed.
2. From inside the landing-page folder, install it into that project only:
   ```bash
   npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
   ```
   If the CLI asks, choose project scope, not global.
3. **Token warning:** the skill is heavy (about 30 KB `SKILL.md` plus 22 reference docs), and while it is in use it runs a finish gate in headless Chrome when Claude stops, with up to 10 minutes per run. Start landing-page work on a fresh 5-hour Claude Pro window.

**Usage:** Adi says *"use taste skill."*

---

## 3. Product App and Landing Page in the Same Repo

Put them in separate folders so Taste Skill never loads during app work:

- `apps/web/`: run recipe 1, and open Claude Code here for app work.
- `apps/landing/`: run recipe 2, and open Claude Code here for landing-page work.

---

## 4. Backend LSPs (Project Scope)

Adi installs these himself inside Claude Code via `/plugin`, choosing project scope, so they only load in repos that need them:

- **Java / Spring Boot:** `jdtls-lsp@claude-plugins-official`
- **Go:** `gopls-lsp@claude-plugins-official`

Agent C prints the reminder and does not run `/plugin` from a shell.
