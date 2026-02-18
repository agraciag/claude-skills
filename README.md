# Claude Code Skills

Reusable [Claude Code](https://claude.com/claude-code) commands for common development patterns.

## Installation

Copy the commands you want to `~/.claude/commands/` to make them available globally:

```bash
# All commands
cp commands/*.md ~/.claude/commands/

# Or just one
cp commands/agent-friendly-landing.md ~/.claude/commands/
```

Then invoke with `/command-name` in any Claude Code session.

## Available Commands

| Command | Description |
|---------|-------------|
| `/agent-friendly-landing` | Make landing pages discoverable by AI agents via `Accept: text/markdown` content negotiation |

## How it works

Claude Code loads `.md` files from `~/.claude/commands/` as slash commands. Each file contains instructions that Claude follows when you invoke the command. Project-level commands go in `.claude/commands/` inside your repo.

## License

MIT
