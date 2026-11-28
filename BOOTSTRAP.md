# BOOTSTRAP.md

Runbook for the agent setting up Claude Code on the user's machine. It works the same on a brand-new Mac and on a new project on an already-configured Mac.

> **Mandatory Rule for Agent:** Never run mutating commands, overwrite files, install anything, or delete files silently. Before EVERY mutating step, explain it and wait for the user's confirmation.

For every install, tell the user:

- **What** it is, in one plain sentence.
- **Why** this setup needs it.
- **Where** it goes on disk.
- **The exact command** you will run.
- **What else it pulls in.** For Homebrew packages, run `brew info <name>` first (read-only) and list its dependencies.
- **How to undo it** (the uninstall command).

For every config file change, show the file before and after.

Read-only checks (listing files, reading configs, `--version`, `brew info`) need no confirmation. Everything else does, one step at a time. If a step fails, stop and report it. Do not improvise a workaround without asking.

---

## Phase 1: Global Setup (Skip What Is Already Done)

### 1.1 Check global state (read-only)

Run these and report the results to the user as a short checklist:

```bash
brew --version
node -v
typescript-language-server --version
gh --version
ls -la ~/.adis-claude
ls -la ~/.claude/CLAUDE.md
cat ~/.claude/settings.json
```

Everything is in place when:

- Homebrew is installed and `node -v` is 22 or newer.
- `typescript-language-server` is installed.
- `~/.claude/CLAUDE.md` matches Karpathy's upstream file. Compare with:
  `curl -fsSL https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md | diff - ~/.claude/CLAUDE.md`
- `~/.claude/settings.json` contains the attribution setting from step 1.5.

If all of that is true, tell the user *"Global setup is already in place."*, offer once to refresh `~/.claude/CLAUDE.md` from upstream, and go to Phase 2. Otherwise, run only the steps below that are still needed, in order.

Either way, run step 1.7 before Phase 2. `gh` is optional and does not count toward "already in place".

### 1.2 Homebrew and Node

**Homebrew** is the standard macOS package manager. It installs into `/opt/homebrew` and is used here to install Node and the language servers.

If it is missing, the user runs the official installer themselves in Terminal, because it asks for their Mac password:

```bash
/bin/bash -c "$(curl -fsSL [https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh](https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh))"
```

The installer prints two `eval` lines at the end that add `brew` to the PATH. Remind the user to run them.

**Node.js** runs the `npx` installers used in the project recipes (Impeccable, Taste Skill). Taste Skill needs version 22 or newer. If it is missing or older, ask to run:

```bash
brew install node
```

It installs into `/opt/homebrew`, along with `npm` and `npx`. Undo: `brew uninstall node`.

### 1.3 Clone or update this repo

Use SSH. First check that it works (read-only):

```bash
ssh -T git@github.com
```

It should say `Hi <github-username>!`. If it doesn't, stop and tell the user their GitHub SSH key isn't set up on this Mac yet.

- If `~/.adis-claude` does not exist, ask to run:
  ```bash
  git clone git@github.com:adivishnu-a/adis-claude.git ~/.adis-claude
  ```
- If it exists, ask to run:
  ```bash
  git -C ~/.adis-claude pull --ff-only
  ```

### 1.4 Fetch the upstream Karpathy `CLAUDE.md`

This is the always-on set of coding guidelines. It is fetched live, untouched, from:

```text
[https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md](https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md)
```

1. If `~/.claude/CLAUDE.md` already exists, warn the user and offer to back it up first:
   ```bash
   mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak-$(date +%Y%m%d-%H%M%S)
   ```
2. Download to a temp file, and only move it into place if the download succeeded and the file is not empty:
   ```bash
   mkdir -p ~/.claude
   tmp=$(mktemp) && curl -fsSL [https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md](https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/CLAUDE.md) -o "$tmp" && [ -s "$tmp" ] && mv "$tmp" ~/.claude/CLAUDE.md
   ```
3. If the fetch fails, stop and report the error. Never leave a partial or empty `~/.claude/CLAUDE.md` behind.

### 1.5 Stop Claude from adding itself to commits and PRs

By default Claude Code:

- ends every commit message with a `Co-Authored-By: Claude` line, which makes GitHub show Claude's icon next to the user's as a co-author;
- ends every pull request description with a "Generated with Claude Code" line.

This setting removes both:

```json
{
  "attribution": {
    "commit": "",
    "pr": ""
  }
}
```

Source: the `attribution.commit` and `attribution.pr` entries in Claude Code's settings reference (`https://code.claude.com/docs/en/settings-reference.md`).

Steps:

1. If `~/.claude/settings.json` does not exist, show the user the content above and ask to create the file with it.
2. If it exists, merge these keys into it without removing any other keys. Show the user the file before and after, and ask before saving.
3. These take effect in new Claude Code sessions.

### 1.6 Global plugins (The user installs these themselves)

Do not run `/plugin` commands from a shell script, and do not edit `~/.zshrc` or export environment variables.

**`typescript-lsp`** gives Claude real TypeScript type checking and go-to-definition, so it stops grep-guessing and wastes fewer tokens. The plugin only launches a language server program, which has to be installed separately. If 1.1 showed it missing, ask to run:

```bash
npm install -g typescript-language-server typescript
```

It installs the `typescript-language-server` and `tsc` commands into Node's global folder (`/opt/homebrew/lib/node_modules`). Undo: `npm uninstall -g typescript-language-server typescript`.

**`context7`** gives Claude live, version-accurate library docs from Upstash Context7, so no debug turns are wasted on outdated APIs. It connects to a hosted server, so nothing else needs installing.

Print these for the user to run inside Claude Code:

```text
/plugin install typescript-lsp@claude-plugins-official
/plugin install context7@claude-plugins-official
```

If the user says they are already installed, skip this.

### 1.7 GitHub CLI (optional)

**`gh`** is GitHub's official command-line tool. Claude uses it for pull requests, issues and CI logs, and it costs no context until it runs.

If 1.1 showed it installed, tell the user its version and skip this step.

If it is missing, run `brew info gh` first and list what it pulls in, then ask to run:

```bash
brew install gh
```

It installs into `/opt/homebrew`. Undo: `brew uninstall gh`.

Tell the user that `gh` overlaps with the GitHub MCP server, so they usually need only one. If they decline because they prefer GitHub MCP, tell them: *"Skipping. I won't install or configure GitHub MCP. Set it up yourself if you want it."*

After installing, tell the user: *"Run `gh auth login` yourself. It opens a browser to sign in to GitHub."*

---

## Phase 2: Current Project Setup (Tailored by Asking the User)

### 2.1 Inspect the current directory (read-only)

Look for stack signals and report what you find:

- `package.json` (and whether it lists `next`, `react`, `tailwindcss`)
- `pom.xml` or `build.gradle` (Java)
- `go.mod` (Go)
- `apps/` folders (monorepo)
- an empty directory (new project)

### 2.2 Ask the user 2 to 3 short questions

Use what you found in 2.1 to suggest a likely answer, but let the user decide.

1. **Backend language:** Java (Spring Boot), Go, or TypeScript / none?
2. **Frontend surface:** which of these?
  - a **product web app** (recipe 1: `impeccable`)
  - a **standalone landing page / portfolio** (recipe 2: `taste-skill`)
  - **both a product app and a landing page in the same repo** (recipe 3)
  - **backend-only** (skip frontend setup)
3. Only if needed: anything unusual about this project (existing design tooling, a subfolder to scope to).

### 2.3 Apply only the chosen recipe

Open `~/.adis-claude/docs/PER_PROJECT_RECIPES.md` and apply only the matching section(s), following the Mandatory Rule for every install and config change.

### 2.4 Final summary

Print a 5-line summary:

```text
Global:   CLAUDE.md, co-author line off, Node <version>, typescript-language-server <present / installed>, gh <present / installed / skipped>
Plugins:  typescript-lsp, context7 <installed / still to install>
Project:  <recipe applied, e.g. impeccable in apps/web, taste-skill in apps/landing>
LSP:      <gopls / jdtls installed + plugin reminder, or none>
Next:     <any /plugin install lines still to run, or "nothing left">
```
