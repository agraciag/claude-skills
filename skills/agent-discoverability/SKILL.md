---
name: agent-discoverability
description: Make a product discoverable, understandable, and usable by AI agents. Use this skill when the user wants to make their product agent-friendly, improve LLM/AI visibility, get found by AI agents, audit how discoverable their site or API is to agents, or plan a multi-week strategy across discovery, comprehension, integration, distribution and measurement. Triggers on phrases like "AI visibility", "agent-friendly", "be found by AI", "LLM discoverability", "make my product discoverable to agents", or when the user is preparing for an agent-driven launch.
---

# Agent Discoverability

A strategic, five-layer playbook for making any product discoverable, understandable, and usable by AI agents. Use this when planning or auditing a product's overall posture toward AI/LLM/agent traffic.

This is the **umbrella** skill. For the tactical implementation of one specific layer (markdown content negotiation), use the companion skill `agent-friendly-landing`. This one tells you *what to do* across the whole surface; the other tells you *how to ship one piece*.

---

## When to use this skill

Trigger this skill when the user is asking strategic questions, such as:

- "How do I get my product found by AI agents?"
- "Why don't LLMs know about my service?"
- "We need to make our API agent-friendly — where do we start?"
- "Audit our site for agent discoverability"
- "We're planning a launch and want agents to be able to integrate"

Do not trigger for narrow tactical asks (e.g., "add an llms.txt file") — those can be handled directly or by more focused skills.

---

## What this skill does

When invoked, walk the user through a five-layer audit and action plan. Each layer answers one question an agent asks before becoming a user. The five layers are progressive: skipping an earlier one undermines the value of later ones.

| Layer | Question | Goal |
|-------|----------|------|
| 1. Discovery | Does this product exist and what is it? | Be findable and identifiable |
| 2. Comprehension | Can I read your content efficiently? | Be parseable without HTML soup |
| 3. Integration | Can I actually call your service? | Be programmatically usable |
| 4. Distribution | Where would I find this when I'm looking? | Be present in the agent's discovery surfaces |
| 5. Measurement | How do I know any of this is working? | Have feedback, not faith |

---

## Process

### Step 1: Audit current state

For each of the five layers, identify what exists, what's missing, what's broken. Be concrete (file paths, URLs, header values, presence in registries). Produce a written audit in `docs/agent-discoverability-audit-YYYY-MM-DD.md`.

For each layer, check the following:

**Layer 1 — Discovery**
- `/llms.txt` at root: present? Includes product name, one-line description, key URLs (docs, OpenAPI, MCP, pricing)?
- `/robots.txt`: present? Does it block AI crawlers (`GPTBot`, `ClaudeBot`, `Google-Extended`, etc.)? If yes, is the block intentional?
- `/sitemap.xml`: present? Includes agent-relevant pages (API docs, OpenAPI spec)?
- JSON-LD structured data in `<head>` of public pages: `Organization`, `WebSite` at minimum?
- Open Graph + Twitter Card metadata: present and accurate?
- Semantic HTML: pages use `<main>`, `<article>`, proper heading hierarchy — not all `<div>`?

**Layer 2 — Comprehension**
- Markdown content negotiation: does `curl -H "Accept: text/markdown" $URL` return markdown?
- `Vary: Accept` header set on negotiated responses?
- Predictable `.md` URLs available as fallback?
- HTML responses advertise markdown via `Link` HTTP header (`Link: <...>; rel="alternate"; type="text/markdown"`)?
- HTML responses include `<link rel="alternate" type="text/markdown">` in `<head>`?
- `/llms-full.txt` available (single-file content dump)?
- The markdown version is *facts-oriented*, not marketing copy with tags stripped?

**Layer 3 — Integration**
- OpenAPI 3.1 spec served at a predictable URL (e.g., `/openapi.json`)?
- MCP server: published to npm, registered in MCP registries (official + community)?
- CLI: published to npm, has self-documenting `--help`, defaults to JSON when stdout is not a TTY?
- Webhooks: HMAC-signed, signature verification documented in the spec?
- Real-time events (WebSocket / SSE) for state changes that matter mid-task?
- Errors returned as structured JSON with stable `code` fields (not free-text prose)?

**Layer 4 — Distribution**
- Published to npm with discoverable scope/name?
- Submitted to MCP registries: official, mcp.so, mcpservers.org, PulseMCP, Glama.ai?
- Submitted to Anthropic skills repo / Claude Code plugin marketplaces?
- Public source repo on GitHub (at least for client-side artifacts)?
- Mentioned in domain-specific directories (Product Hunt, dev.to, relevant subreddits, AI tool indexes)?
- Inbound links from adjacent products' docs?

**Layer 5 — Measurement**
- LLM knowledge audit performed recently? Ask Claude/GPT/Gemini: "what is X?", "how do I use X?", "what does X cost?"
- Access logs separate agent vs human traffic by User-Agent?
- Tracking markdown vs HTML request ratio?
- Tracking `/openapi.json` fetch rate vs actual API calls?
- npm download metrics for CLI/MCP/SDK?

### Step 2: Score and prioritize

For each gap found, score on a 2-axis grid:
- **Impact**: how much does fixing this move the needle? (Low / Medium / High)
- **Effort**: how much engineering work? (Hours / Days / Weeks)

Prioritize: high-impact + low-effort first. Common quick wins: `/llms.txt`, robots.txt audit, JSON-LD Organization tag, OpenAPI spec exposure.

Layer order is a sensible default (1 → 2 → 3 → 4 → 5), but small fixes in later layers can ship in parallel with bigger ones in earlier layers.

### Step 3: Produce an action plan

Output an action plan as a TODO file in the user's repo (`docs/orchestrator/` or wherever their convention is). Group by layer. Each item: concrete task, owner (if multi-person), estimated effort, dependencies.

### Step 4: Recommend ongoing measurement

Before closing the skill invocation, recommend the user set up:
- Recurring LLM knowledge audit (monthly or per major shipment)
- Agent traffic separation in analytics
- A re-audit checkpoint after each significant shipment

---

## Key principles

- **Layers stack.** Don't optimize layer 4 (distribution) when layer 1 (discovery) is missing — agents will find you and then bounce because there's no `llms.txt` to orient them.
- **Agent-friendliness is not SEO.** SEO optimizes for human-search-engine pipelines. This optimizes for LLM-and-agent pipelines. Some artifacts overlap (sitemap, structured data); the incentives and priorities differ.
- **Measurement is asymmetric.** You can literally ask the models what they know. Use that feedback loop — it's uniquely direct and free.
- **Open-source is partly a distribution decision.** Public repos feed future training corpora. Don't open the moat (matching algorithms, business logic), but consider opening the trust layer (policy engines, PII redaction, audit code) — it doubles as marketing.
- **Discovery surfaces evolve.** The artifacts above are the 2026 baseline. Re-evaluate annually.

---

## Companion skills

- **`agent-friendly-landing`** — focused skill for shipping the comprehension layer (markdown content negotiation) in a specific framework. Invoke after this skill identifies layer-2 gaps.
- **`security-audit`** — useful when opening any code publicly; run before publishing repos that will be inspected by agents and humans.

---

## Output artifacts

When the skill completes a full pass, the user should have:

1. An audit document: `docs/agent-discoverability-audit-YYYY-MM-DD.md` — current state per layer, gaps, scores.
2. An action plan: layered TODO file ready for execution.
3. Measurement scaffolding: at minimum, the recurring LLM-knowledge-audit habit established and the first baseline captured.

These artifacts are durable — they should be reusable for re-audits at any future checkpoint.

---

## Notes for the agent invoking this skill

- This is a strategic skill, not a code-generating one. The deliverables are documents and decisions, not files of code.
- Be honest about the user's current state. Most products will fail most checks initially — that's normal and not a failure to call out gently. The audit is the point.
- When the user asks for tactical implementation of any specific layer, hand off to the appropriate companion skill or implement directly. This skill's job is the *plan*, not every line of code.
- Allow 1-2 hours for a thorough audit of a small-to-medium project. Larger products may need to scope to a subset (e.g., just public API + landing, not the full app).
