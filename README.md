# Claude Skills

Reusable skills and slash commands for [Claude Code](https://claude.com/claude-code) and Claude.ai.

Skills follow the [Anthropic Skills format](https://github.com/anthropics/skills) — each skill is a folder with a `SKILL.md` containing YAML frontmatter (name, description) and markdown instructions. They can auto-trigger based on context or be invoked manually as slash commands.

## Available Skills

### `security-audit` — Gemini Security Audit

Runs a security audit on your codebase using Google Gemini 2.5 Pro as an external auditor.

**How it works:** Claude reads the files in scope, packages them into a self-contained markdown bundle, pipes it to `gemini-cli` with a security auditor system prompt, and saves the structured findings.

**Use when:** You've added new routes, auth logic, payment flows, or any security-sensitive code and want a second opinion.

**Requires:** `gemini-cli` installed and authenticated (`npm i -g @google/gemini-cli`).

**Output:** Structured findings rated CRITICAL/HIGH/MEDIUM/LOW/INFO with file paths, descriptions, impact, and recommendations.

---

### `agent-friendly-landing` — Agent-Discoverable Landing Page

Makes your landing page consumable by AI agents via HTTP content negotiation (`Accept: text/markdown`).

**How it works:** Claude creates a markdown version of your landing page optimized for agents (facts, not marketing), adds content negotiation middleware, and sets up discovery headers (`Link: rel="alternate"`).

**Use when:** You have a developer-facing product and want AI agents to discover and understand your API/service programmatically.

**Requires:** Nothing external. Works with Astro, Next.js, Cloudflare Workers, or any framework with middleware support.

**Output:** Markdown landing page, content negotiation middleware, and `Vary: Accept` / `Link` headers.

---

### `agent-discoverability` — Five-Layer Discoverability Playbook

Strategic, conceptual umbrella skill for making a product discoverable, understandable, and usable by AI agents end-to-end. Covers Discovery, Comprehension, Integration, Distribution, and Measurement.

**How it works:** Claude audits the current state of your product across all five layers, scores gaps by impact and effort, and produces an action plan as a layered TODO. Complementary to `agent-friendly-landing` (which ships one specific layer); this one decides *what to ship across the whole surface*.

**Use when:** You're planning or auditing a product's overall posture toward AI/LLM/agent traffic — not just implementing one tactic. Good triggers: "make my product agent-friendly", "why don't LLMs know about us", "audit our discoverability", "we're preparing for an agent-driven launch".

**Requires:** Nothing external. Read-mostly skill — outputs documents, not code.

**Output:** Audit doc (per-layer current state + gaps), prioritized action plan, and a recurring-measurement habit.

---

## Repository Structure

```
skills/
  security-audit/
    SKILL.md              # Anthropic Skills format (auto-trigger + full instructions)
  agent-friendly-landing/
    SKILL.md
  agent-discoverability/
    SKILL.md
commands/                 # Symlinks for slash command compatibility
  security-audit.md       -> ../skills/security-audit/SKILL.md
  agent-friendly-landing.md -> ../skills/agent-friendly-landing/SKILL.md
  agent-discoverability.md  -> ../skills/agent-discoverability/SKILL.md
```

## Installation

### As slash commands (manual invocation via `/command-name`)

**From another Claude Code session (via `gh`):**

```bash
# 1. Browse the catalog
gh api repos/agraciag/claude-skills/readme --jq .content | base64 -d

# 2. Read a specific skill before installing
gh api repos/agraciag/claude-skills/contents/skills/security-audit/SKILL.md --jq .content | base64 -d

# 3. Install a specific skill as slash command
mkdir -p .claude/commands
gh api repos/agraciag/claude-skills/contents/skills/security-audit/SKILL.md --jq .content | base64 -d > .claude/commands/security-audit.md

# 4. Install all skills as slash commands
for dir in $(gh api repos/agraciag/claude-skills/contents/skills --jq '.[].name'); do
  gh api "repos/agraciag/claude-skills/contents/skills/$dir/SKILL.md" --jq .content | base64 -d > ".claude/commands/$dir.md"
done
```

**Manual:**

```bash
git clone https://github.com/agraciag/claude-skills.git
cp claude-skills/skills/security-audit/SKILL.md .claude/commands/security-audit.md
```

**Global (all projects):**

```bash
cp claude-skills/skills/*/SKILL.md ~/.claude/commands/  # rename as needed
```

### As auto-triggering skills

Copy the skill folder into your project or global skills directory. Claude will auto-trigger the skill based on the `description` in the YAML frontmatter when the context matches.

```bash
cp -r claude-skills/skills/security-audit ~/.claude/skills/
```

## How it works

- **Skills** (`SKILL.md` with YAML frontmatter) can auto-trigger when Claude detects a matching context based on the `description` field. They live in `skills/<name>/SKILL.md` and can include bundled resources (`scripts/`, `references/`, `assets/`).
- **Slash commands** (`.claude/commands/*.md`) are invoked manually with `/command-name`. The `commands/` directory contains symlinks to the `SKILL.md` files for backward compatibility.

Both formats use the same markdown instructions — the only difference is the YAML frontmatter and folder structure that enable auto-triggering.

## License

MIT
