# Per-Project Recipes

Copy-ready setup for each kind of project. Agent C applies only the recipe Adi picked in `BOOTSTRAP.md` Phase 2, and confirms with Adi before every command and every config file.

All tools here are maintained upstream. This repo does not copy their files or add rules of its own. If an upstream command or flag has changed, follow the upstream README and tell Adi what changed.

---

## 1. Product Web App Only -> `pbakaus/impeccable`

For Next.js, React, Tailwind, shadcn/ui product apps.

1. Install, scoped to this project:
   ```bash
   npx impeccable install --providers=claude --scope=project
   ```
   Accept the edit hook when asked. It is a Rust checker with 62 rules that runs on edits and uses 0 LLM tokens.
2. Inside Claude Code, run once per project:
   ```text
   /impeccable init
   ```
3. Set `.impeccable/config.json` to:
   ```json
   {
     "buildPath": "code",
     "telemetry": false
   }
   ```
   If the file already has other keys, merge these two in instead of overwriting.

**Usage:** Adi says *"use impeccable"* when designing, refining, or auditing UI.

---

## 2. Standalone Landing Page / Portfolio Only -> `Leonxlnx/taste-skill`

1. Install it **only** inside the dedicated landing-page or portfolio folder, following the current install steps in the `Leonxlnx/taste-skill` README. Never install it globally.
2. **Token warning:** Taste Skill v2.5+ is heavy: a ~30 KB `SKILL.md`, 5 reference docs, and a `Stop` hook that runs a headless-Chrome check for up to 600 seconds. Start landing-page work on a fresh 5-hour Claude Pro window.

**Usage:** Adi says *"use taste skill."*

---

## 3. Both Product App and Landing Page in the Same Project

Goal: no hook clash. Taste Skill's `Stop` hook must never fire during product-app sessions, and its styles must not bleed into the app.

### Recommended: monorepo subfolders

```text
<repo>/
├── apps/web/       # product app      -> impeccable only
└── apps/landing/   # marketing site   -> taste-skill only
```

1. Put the product app in `apps/web/` and the landing page in `apps/landing/`.
2. Inside `apps/web/`, follow recipe 1 (`impeccable`, with `"buildPath": "code"` and `"telemetry": false`).
3. Inside `apps/landing/`, follow recipe 2 (`taste-skill`).
4. Open Claude Code from `apps/web/` for app work, and from `apps/landing/` (on a fresh 5-hour window) for landing-page work.

Because each tool is scoped to its own folder, Taste Skill's `Stop` hook (`.taste-skill/build.json`) never runs in app sessions, and the two design systems stay separate.

### Fallback: single Next.js repo with app and marketing routes

Use this only when splitting into `apps/` is not practical.

1. Install `impeccable` at the repo root (recipe 1). Its edit hook costs 0 tokens, so it is safe everywhere.
2. Install `taste-skill` **without** enabling its `Stop` hook at the root or globally, so it cannot take over product-app turns.
3. Invoke it explicitly on the marketing route only:
   ```text
   use taste skill on src/app/(marketing)
   ```
4. Run its Chrome verification check manually, only when finishing the landing page.

---

## 4. Backend Language LSPs (Project Scope Only)

Adi installs these himself inside Claude Code via `/plugin`, choosing **project scope**, so they do not use RAM in repos that do not need them.

- **Java / Spring Boot:** `jdtls-lsp@claude-plugins-official`
- **Go:** `gopls-lsp@claude-plugins-official`

Agent C prints the reminder and does not try to run `/plugin` from a shell.
