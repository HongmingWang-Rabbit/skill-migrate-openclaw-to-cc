# Migrate OpenClaw to Claude Code

A [Claude Code](https://claude.ai/claude-code) skill that automates the migration of an OpenClaw automation system to Claude Code.

## What It Does

This skill provides a complete 11-phase playbook for migrating from OpenClaw to:

- **Claude Code** — core agent runtime
- **macOS launchd** — cron job scheduling
- **MCP server** — memory, cron, project, and notification tools
- **Telegram channel** — remote messaging via bot

## Phases

| Phase | Description |
|-------|-------------|
| 1. Read OpenClaw | Inventory all config, crons, memory, credentials, and workspace files |
| 2. Create Repo | Scaffold the business-intelligent repo with standard directory structure |
| 3. Migrate Config | Transfer env config, `CLAUDE.md`, and `settings.json` |
| 4. Migrate Memory | Convert OpenClaw memory files to repo-based memory system |
| 5. Migrate Crons | Extract prompts, generate launchd plists, set up logging |
| 6. Build MCP Server | Memory, cron, project, notification, and config tools |
| 7. Telegram | Configure bot, plugin, and access controls |
| 8. Security | Pre-commit secret scanner, .gitignore, protective hooks |
| 9. Symlinks | Wire everything up with setup script + portability instructions |
| 10. Stop OpenClaw | Gracefully shut down OpenClaw without deleting archives |
| 11. Verify | Validate crons, MCP, Telegram, and memory |

## Usage

### Install

Add to your Claude Code skills:

```bash
claude mcp add-skill https://github.com/HongmingWang-Rabbit/skill-migrate-openclaw-to-cc
```

Or manually copy `skill-migrate-openclaw-to-cc.md` into your `~/.claude/skills/` directory.

### Run

```bash
claude
# Then type:
# /migrate-openclaw-to-cc
```

Or invoke directly:

```bash
claude -p "Migrate my OpenClaw setup to Claude Code using the migrate-openclaw-to-cc skill"
```

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed
- An existing OpenClaw installation at `~/.openclaw/`
- tsx (`pnpm add -g tsx`)
- macOS (launchd is used for cron scheduling)

## Key Gotchas

- MCP servers must be registered in `~/.claude.json`, not just `settings.json`
- Use absolute paths for all MCP server scripts — `cwd` is unreliable
- Stop OpenClaw gateway before starting Claude Code Telegram channel
- `--print` mode can't write to `~/.claude/memory/` — keep memory in the repo

## License

MIT
