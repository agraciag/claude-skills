# Claude Code Skills

Reusable [Claude Code](https://claude.com/claude-code) slash commands for common development patterns.

## Available Skills

### `/security-audit` — Gemini Security Audit

Runs a security audit on your codebase using Google Gemini 2.5 Pro as an external auditor.

**How it works:** Claude reads the files in scope, packages them into a self-contained markdown bundle, pipes it to `gemini-cli` with a security auditor system prompt, and saves the structured findings.

**Use when:** You've added new routes, auth logic, payment flows, or any security-sensitive code and want a second opinion.

**Requires:** `gemini-cli` installed and authenticated (`npm i -g @google/gemini-cli`).

**Output:** Structured findings rated CRITICAL/HIGH/MEDIUM/LOW/INFO with file paths, descriptions, impact, and recommendations.

---

### `/agent-friendly-landing` — Agent-Discoverable Landing Page

Makes your landing page consumable by AI agents via HTTP content negotiation (`Accept: text/markdown`).

**How it works:** Claude creates a markdown version of your landing page optimized for agents (facts, not marketing), adds content negotiation middleware, and sets up discovery headers (`Link: rel="alternate"`).

**Use when:** You have a developer-facing product and want AI agents to be able to discover and understand your API/service programmatically.

**Requires:** Nothing external. Works with Astro, Next.js, Cloudflare Workers, or any framework with middleware support.

**Output:** Markdown landing page, content negotiation middleware, and `Vary: Accept` / `Link` headers.

---

## Installation

### From another Claude Code session (via `gh`)

```bash
# Browse this README first
gh api repos/agraciag/claude-skills/readme --jq .content | base64 -d

# Install a specific skill
mkdir -p .claude/commands
gh api repos/agraciag/claude-skills/contents/commands/security-audit.md --jq .content | base64 -d > .claude/commands/security-audit.md

# Install all skills
for f in $(gh api repos/agraciag/claude-skills/contents/commands --jq '.[].name'); do
  gh api "repos/agraciag/claude-skills/contents/commands/$f" --jq .content | base64 -d > ".claude/commands/$f"
done
```

### Manual

```bash
git clone https://github.com/agraciag/claude-skills.git
cp claude-skills/commands/security-audit.md .claude/commands/
```

### Global (available in all projects)

```bash
cp commands/*.md ~/.claude/commands/
```

After installing, invoke with `/command-name` in any Claude Code session.

## How it works

Claude Code loads `.md` files from `.claude/commands/` (project) or `~/.claude/commands/` (global) as slash commands. Each file contains structured instructions that Claude follows when you invoke the command.

## License

MIT
