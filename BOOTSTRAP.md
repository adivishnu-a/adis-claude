# BOOTSTRAP.md

Runbook for the agent setting up Claude Code on Adi's machine. It works the same on a brand-new Mac and on a new project on an already-configured Mac.

> **Mandatory Rule for Agent C:** Never run mutating commands, overwrite files, install project tooling, or delete symlinks silently. Before EVERY mutating step, briefly explain what you are about to do (exact URL, path, or command) and wait for Adi's confirmation.

Read-only checks (listing files, reading configs, `git status`) need no confirmation. Everything else does, one step at a time. If a step fails, stop and report it. Do not improvise a workaround without asking.

---

## Phase 1: Global Setup Check (Skip If Already Configured)

### 1.1 Check global state (read-only)

Run these checks and report the results to Adi in a short list:

```bash
ls -la ~/.adis-claude 2>/dev/null
ls -la ~/.claude/CLAUDE.md 2>/dev/null
head -20 ~/.claude/CLAUDE.md 2>/dev/null
ls -la ~/.claude/skills/audit 2>/dev/null
```

Decide:

- **`~/.claude/CLAUDE.md`** is set up correctly if its content matches Karpathy's upstream guidelines (`https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md`). You can compare with `curl -fsSL <url> | diff - ~/.claude/CLAUDE.md`.
- **A stale legacy link** exists if `~/.claude/skills/audit` exists and points into `adis-claude`.

If `~/.claude/CLAUDE.md` is set up correctly and there are no stale links, tell Adi: *"Global setup is already in place."* Offer once to refresh `~/.claude/CLAUDE.md` from upstream (only if he wants), then go straight to Phase 2.

Otherwise, run the steps below that are still needed, in order.

### 1.2 Clone or update this repo

Use SSH. First check that it works (read-only):

```bash
ssh -T git@github.com
```

It should say `Hi adivishnu-a!`. If it doesn't, stop and tell Adi his GitHub SSH key isn't set up on this Mac yet.

- If `~/.adis-claude` does not exist, ask to run:
  ```bash
  git clone git@github.com:adivishnu-a/adis-claude.git ~/.adis-claude
  ```
- If it exists, ask to run:
  ```bash
  git -C ~/.adis-claude pull --ff-only
  ```

### 1.3 Fetch the upstream Karpathy `CLAUDE.md`

Source (untouched, always fetched live, never copied into this repo):

```text
https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md
```

Steps, each confirmed with Adi:

1. If `~/.claude/CLAUDE.md` already exists, warn Adi and offer to back it up first:
   ```bash
   mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak-$(date +%Y%m%d-%H%M%S)
   ```
2. Download to a temp file, and only move it into place if the download succeeded and the file is not empty:
   ```bash
   mkdir -p ~/.claude
   tmp=$(mktemp) && curl -fsSL https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md -o "$tmp" && [ -s "$tmp" ] && mv "$tmp" ~/.claude/CLAUDE.md
   ```
3. If the fetch fails, stop and report the error. Never leave a partial or empty `~/.claude/CLAUDE.md` behind.

### 1.4 Remove the stale legacy link (only if found in 1.1)

If `~/.claude/skills/audit` points into `adis-claude`, ask to run:

```bash
rm ~/.claude/skills/audit
```

### 1.5 Global plugins (Adi installs these himself)

Do not run `/plugin` commands from a shell script and do not edit `~/.zshrc` or export environment variables. Explain each plugin in one line and print the commands for Adi to run inside Claude Code:

```text
/plugin install typescript-lsp@claude-plugins-official
/plugin install context7@claude-plugins-official
```

- `typescript-lsp`: real TypeScript type checking and go-to-definition, so the agent stops grep-guessing and saves tokens.
- `context7`: Upstash Context7 live, version-accurate library docs, so no debug turns are wasted on outdated APIs.

If Adi says they are already installed, skip this.

---

## Phase 2: Current Project Setup (Tailored by Asking Adi)

### 2.1 Inspect the current directory (read-only)

Look for stack signals and report what you find:

- `package.json` (and whether it lists `next`, `react`, `tailwindcss`)
- `pom.xml` or `build.gradle` (Java)
- `go.mod` (Go)
- `apps/` folders (monorepo)
- an empty directory (new project)

### 2.2 Ask Adi 2 to 3 short questions

Use what you found in 2.1 to suggest a likely answer, but let Adi decide.

1. **Backend language:** Java (Spring Boot), Go, or TypeScript / none?
2. **Frontend surface:** which of these?
   - a **product web app** (recipe: `impeccable`)
   - a **standalone landing page / portfolio** (recipe: `taste-skill`)
   - **both a product app and a landing page in the same repo** (recipe: dual coexistence)
   - **backend-only** (skip frontend setup)
3. Only if needed: anything unusual about this project (existing design tooling, a subfolder to scope to).

### 2.3 Apply only the chosen recipe

Open `~/.adis-claude/docs/PER_PROJECT_RECIPES.md` (or `docs/PER_PROJECT_RECIPES.md` on GitHub) and apply only the matching section(s). Confirm with Adi before every install command and before creating or editing any config file.

### 2.4 Final summary

Print a 5-line summary:

```text
Global:   ~/.claude/CLAUDE.md (Karpathy upstream) <present / refreshed / created>
Plugins:  typescript-lsp, context7 <installed / still to install>
Project:  <recipe applied, e.g. impeccable in apps/web, taste-skill in apps/landing>
LSP:      <jdtls-lsp / gopls-lsp reminder, or none>
For Adi:  <any /plugin install lines still to run, or "nothing left">
```
