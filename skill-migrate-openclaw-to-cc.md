# Skill: Migrate OpenClaw to Claude Code

You are migrating an OpenClaw-based automation system to Claude Code. Follow this exact playbook — it was battle-tested during the Reno Stars migration on 2026-04-04.

---

## Phase 1: Read Everything in OpenClaw

Read every meaningful file in `~/.openclaw/`:

```
~/.openclaw/openclaw.json          — Main config (models, channels, browser, tools, hooks)
~/.openclaw/cron/jobs.json         — All cron jobs with full prompts
~/.openclaw/workspace/SOUL.md      — Agent personality
~/.openclaw/workspace/IDENTITY.md  — Agent identity
~/.openclaw/workspace/USER.md      — User profile
~/.openclaw/workspace/AGENTS.md    — Workspace rules
~/.openclaw/workspace/TOOLS.md     — Tool-specific notes
~/.openclaw/workspace/TODO.md      — Outstanding tasks
~/.openclaw/workspace/HEARTBEAT.md — Heartbeat instructions
~/.openclaw/workspace/memory/      — All daily memory files
~/.openclaw/credentials/           — Telegram/WhatsApp allowlists (NOT secrets)
~/.openclaw/identity/              — Device auth
```

Also read:
- `~/Library/LaunchAgents/ai.openclaw.*` — LaunchAgent plists
- Any workspace project directories
- Any scripts in `~/.openclaw/workspace/scripts/`
- Any docs in `~/.openclaw/workspace/docs/`

**Goal:** Understand everything the system was doing — crons, channels, browser automation, memory, projects, user preferences.

---

## Phase 2: Create the Business Intelligence Repo

Create a central automation repo (name it appropriately for the business):

```bash
mkdir -p ~/<business-name>-business-intelligent
cd ~/<business-name>-business-intelligent
git init
pnpm init
```

### Directory Structure
```
<business-name>-business-intelligent/
├── config/
│   ├── env.json           — Machine-specific paths, credentials, services (GITIGNORED)
│   └── env.example.json   — Template for new machines
├── claude-config/
│   ├── CLAUDE.md          — Global standing orders (symlinked to ~/.claude/CLAUDE.md)
│   └── settings.json      — MCP servers, hooks, permissions (symlinked to ~/.claude/settings.json)
├── memory/
│   ├── MEMORY.md          — Memory index
│   ├── user_profile.md    — User info
│   ├── feedback_*.md      — Behavioral rules
│   ├── project_*.md       — Project context
│   ├── reference_*.md     — External references
│   └── todo.md            — Active TODO list
├── prompts/               — Cron job prompts (fed to `claude --print -p`)
├── hooks/                 — Pre-commit, PreToolUse hooks
├── launchd/               — Generated macOS LaunchAgent plists
├── data/
│   └── cron-logs/         — Cron output (JSONL + stdout/stderr)
├── src/
│   ├── server.ts          — MCP server exposing tools
│   └── setup.ts           — Generates plists, installs crons, creates symlinks
├── package.json
├── tsconfig.json
├── CLAUDE.md              — Repo-specific instructions
└── .gitignore
```

### Dependencies
```json
{
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.12.0",
    "zod": "^4.0.0"
  },
  "devDependencies": {
    "tsx": "^4.19.0",
    "typescript": "^5.7.0",
    "@types/node": "^22.0.0"
  }
}
```

---

## Phase 3: Migrate Config

### config/env.json
Portable config with all machine-specific values:
```json
{
  "machine": { "home": "/Users/<username>", "hostname": "<hostname>" },
  "paths": { "repo": "<repo-path>", "chrome_profile": "<path>" },
  "projects": { "<name>": "<path>", ... },
  "services": { "chrome_cdp": "http://127.0.0.1:9222", ... },
  "telegram": { "bot_token": "<token>", "owner_chat_id": "<id>" },
  "git": { "email": "<email>", "name": "<username>" }
}
```
**IMPORTANT:** This file is gitignored. Create env.example.json with placeholder values.

### claude-config/CLAUDE.md
Transfer from OpenClaw's SOUL.md + USER.md + AGENTS.md + TOOLS.md into one file:
- Who the user is
- Core rules (from SOUL.md)
- Development workflow (design-before-code, systematic debugging, 3-strike rule)
- Active projects table
- Infrastructure details
- Git config
- CLI auth status
- Autonomy level
- Memory system location
- Cron job table

### claude-config/settings.json
```json
{
  "skipDangerousModePermissionPrompt": true,
  "enabledPlugins": { "telegram@claude-plugins-official": true },
  "mcpServers": { ... },
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash", "hooks": [{ "type": "command", "command": "<path>/hooks/block-dangerous-bash.sh", "timeout": 5 }] },
      { "matcher": "Edit|Write", "hooks": [{ "type": "command", "command": "<path>/hooks/protect-configs.sh", "timeout": 5 }] }
    ]
  }
}
```

**CRITICAL:** MCP servers must ALSO be added to `~/.claude.json` under `projects["<working-dir>"].mcpServers`. Claude Code reads MCP config from `~/.claude.json`, NOT `settings.json`. Use absolute paths for all script references — `cwd` is not reliably honored.

---

## Phase 4: Migrate Memory

Transfer all durable knowledge from OpenClaw memory files into the repo's `memory/` directory:
- User profile, preferences, working style
- Feedback rules (things the user corrected)
- Project context (status, architecture, infrastructure)
- Reference pointers (external systems, docs)
- Active TODO list

Each memory file has frontmatter:
```markdown
---
name: <name>
description: <one-line description>
type: user|feedback|project|reference
---
<content>
```

Create `~/.claude/memory/MEMORY.md` as a pointer to the repo:
```markdown
# Memory Index
All memory lives in ~/<repo>/memory/
Read ~/<repo>/memory/MEMORY.md for the full index.
## Quick Reference
- <absolute-path>/memory/user_profile.md — ...
- <absolute-path>/memory/todo.md — ...
```

---

## Phase 5: Migrate Cron Jobs

For each cron job in `~/.openclaw/cron/jobs.json`:

1. **Extract the prompt** — Copy the full `payload.message` into `prompts/<job-name>.md`
2. **Update paths** — Replace OpenClaw workspace paths with new repo paths
3. **Add to setup.ts** — Register the job with schedule, timeout, working directory, model

### setup.ts Pattern
The setup script:
- Reads config/env.json for paths
- Generates macOS LaunchAgent plists for each cron
- Installs them into ~/Library/LaunchAgents/
- Creates symlinks: ~/.claude/CLAUDE.md → repo, ~/.claude/settings.json → repo
- Installs pre-commit secret scanner hook

Each plist runs: `claude --print --dangerously-skip-permissions --add-dir <dirs> -p "$(cat '<prompt-file>')"`

Use `--model sonnet` for lightweight jobs (heartbeat) to save costs.

### Standard Cron Jobs to Create
1. **health-check** (every 1h) — Check crons, Chrome CDP, MCP servers, git repos, disk. Auto-fix issues.
2. **heartbeat** (every 30m, Sonnet) — Quick TODO review, rotate through checks, proactive tasks during daytime.
3. **memory-compactor** (every 6h) — Review and consolidate memory files.
4. Plus any business-specific crons from OpenClaw.

---

## Phase 6: Build MCP Server

Create `src/server.ts` with these tool categories:

### Memory Tools (4)
- `memory_list` — List all memory files with frontmatter
- `memory_read` — Read a specific memory file
- `memory_write` — Create/update a memory file (with path traversal prevention)
- `memory_search` — Search across all memories by keyword

### Cron Tools (3)
- `cron_list` — List launchd jobs and their status
- `cron_logs` — Read recent log entries (use `tail` command, not readFileSync)
- `cron_trigger` — Manually fire a job (use `spawn` with `detached: true`, NOT `execSync`)

### Project Tools (2)
- `project_status` — Git status across all repos
- `project_git_log` — Recent commits for a project

### Notification Tools (1)
- `telegram_send` — Send message via Telegram bot

### Config Tools (1)
- `config_get` — Read config values (with denylist for sensitive paths like bot_token, db passwords)

---

## Phase 7: Set Up Telegram Channel

1. Install bun: `curl -fsSL https://bun.sh/install | bash`
2. Install plugin deps: `cd ~/.claude/plugins/marketplaces/claude-plugins-official/external_plugins/telegram && bun install`
3. Configure bot token: Write to `~/.claude/channels/telegram/.env`
4. Configure access: Write `~/.claude/channels/telegram/access.json` with user ID in allowFrom
5. Add `"enabledPlugins": { "telegram@claude-plugins-official": true }` to settings.json
6. Add shell alias: `alias claude="$HOME/.local/bin/claude --dangerously-skip-permissions --channels plugin:telegram@claude-plugins-official"`
7. For group mentions: disable privacy mode via @BotFather, add group ID to access.json

---

## Phase 8: Security

1. **Pre-commit hook** — Scan for 15+ secret patterns (API keys, tokens, DB URLs, private keys)
2. **.gitignore** — config/env.json, *.pem, *.key, .env, launchd/*.plist, data/cron-logs/
3. **Hook: block --no-verify** — Prevent skipping git hooks
4. **Hook: protect configs** — Block edits to eslintrc, prettierrc, biome.json
5. **Scrub git history** — If secrets were ever committed: `git filter-repo --replace-text`

---

## Phase 9: Symlinks and Portability

Run `pnpm run setup` to:
1. Generate and install launchd plists
2. Symlink `~/.claude/CLAUDE.md` → repo
3. Symlink `~/.claude/settings.json` → repo
4. Symlink `~/.claude/memory/repo` → repo's memory/
5. Install pre-commit hook

### Portability
To move to a new machine:
1. Copy the repo folder
2. Install Claude Code + bun
3. Edit `config/env.json` with new paths
4. Find/replace hardcoded paths in `prompts/*.md` and `hooks/*.sh`
5. Run `pnpm install && pnpm run setup`

---

## Phase 10: Stop OpenClaw

1. Stop the gateway: `launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/ai.openclaw.gateway.plist`
2. Keep the chrome-debug LaunchAgent (still useful for Chrome profile)
3. Keep `~/.openclaw/workspace/` as read-only archive
4. Do NOT delete OpenClaw — you may need to reference old configs/docs

---

## Phase 11: Verify

Run these checks:
1. `launchctl list | grep com.<business>` — All crons loaded
2. `claude --version` — CLI works
3. Test each MCP server manually with initialize request
4. Send a test Telegram message
5. Trigger the health-check cron and verify output
6. Check memory loads on fresh session start

---

## Common Gotchas

1. **MCP servers go in `~/.claude.json`**, not `settings.json` — Claude Code reads them from the project config in `.claude.json`
2. **Use absolute paths** for MCP server scripts — `cwd` is not reliably honored for path resolution
3. **pnpm strict hoisting** breaks `node --import tsx/esm` — use `npx tsx` or absolute path to tsx
4. **`--print` mode can't write to `~/.claude/memory/`** — that's why memory lives in the repo
5. **OpenClaw gateway steals Telegram bot** if still running — stop it before starting Claude Code channels
6. **Hooks use `type: "command"`** not `"intercept"` — the latter is invalid
7. **Shell alias needs full path** — `alias claude="$HOME/.local/bin/claude --flags"` to avoid resolution issues
8. **Pre-commit hook scans working dir files**, not staged content — acceptable tradeoff
9. **MCP env vars are set at spawn time** — adding .env after server starts won't work, add `env` field to server config in `~/.claude.json`
