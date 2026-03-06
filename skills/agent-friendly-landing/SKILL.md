---
name: agent-friendly-landing
description: Make landing pages discoverable and consumable by AI agents via HTTP content negotiation (Accept text/markdown). Use this skill when the user wants to make their site agent-friendly, add markdown content negotiation, implement llms.txt or agent discovery, serve different content to AI agents vs browsers, or follow Cloudflare's markdown-for-agents convention.
---

# Agent-Friendly Landing Page

Make the landing page discoverable and consumable by AI agents using HTTP content negotiation.

## What to implement

### 1. Markdown version of the landing page

Create a markdown file optimized for AI agents with:
- Project name and one-line description
- Quick Start (curl example or code snippet)
- API endpoints table (method, path, description)
- Authentication details
- Pricing (if applicable)
- Available features/skills
- Links (API, docs, contact)
- Waitlist or signup instructions

Keep it concise and structured — agents don't need marketing copy, they need facts.

### 2. Content negotiation middleware

When a request to `/` includes `Accept: text/markdown`, return the markdown file instead of HTML.

```
Request:  Accept: text/markdown  →  Response: Content-Type: text/markdown; charset=utf-8
Request:  Accept: text/html      →  Response: normal HTML page
```

Always include `Vary: Accept` header on both responses.

This follows Cloudflare's convention: https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/

### 3. Discovery headers (critical)

Agents won't know markdown is available unless you tell them. Add both:

**HTTP header** on HTML responses to `/`:
```
Link: </>; rel="alternate"; type="text/markdown"
```

**HTML tag** in `<head>`:
```html
<link rel="alternate" type="text/markdown" href="/" />
```

The HTTP header is more important — agents see it before parsing the body.

## Framework-specific notes

### Astro + Cloudflare Pages
- Use `output: "server"` so the middleware runs at request time (not just build time)
- Mark non-root pages as `export const prerender = true` for performance
- Import markdown as raw: `import md from "./content/landing.md?raw"`
- Middleware goes in `src/middleware.ts` using `defineMiddleware`

### Next.js
- Use `middleware.ts` at project root
- Check `request.headers.get("Accept")` and return `NextResponse` with markdown

### Plain Cloudflare Worker
- Check `Accept` header in the fetch handler before serving static assets

## Verification

After implementing, verify with:
```bash
# Should return markdown
curl -H "Accept: text/markdown" https://yoursite.com/

# Should return HTML with Link header
curl -sI https://yoursite.com/ | grep -i link
# Expected: Link: </>; rel="alternate"; type="text/markdown"

# Should have <link rel="alternate"> in HTML
curl -s https://yoursite.com/ | grep 'rel="alternate"'
```
