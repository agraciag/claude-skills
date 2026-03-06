---
name: security-audit
description: Run a security audit on code changes using Google Gemini 2.5 Pro as an external auditor. Use this skill when the user wants to audit recently changed code for vulnerabilities, review security of new features, check auth logic, validate payment flows, or get a second opinion on security-sensitive code. Also trigger when the user mentions security review, penetration testing, vulnerability assessment, or OWASP concerns.
compatibility: Requires gemini-cli (npm i -g @google/gemini-cli) installed and authenticated via OAuth.
---

# Security Audit via Gemini

Run a security audit on your codebase using Google Gemini 2.5 Pro as an external auditor. Claude reads the files in scope, packages them into a self-contained markdown bundle, pipes it to gemini-cli with a security auditor system prompt, and saves the structured findings.

## Prerequisites

- `gemini-cli` installed globally: `npm i -g @google/gemini-cli`
- Authenticated via OAuth (run `gemini` once in terminal to set up)
- Model: `gemini-2.5-pro` (best results for security analysis)

## Process

1. **Identify scope**: Determine which files/features need auditing. If the user specifies areas (e.g., "audit billing and auth"), focus on those. Otherwise, identify recently changed files via `git diff` or ask the user.

2. **Read all relevant source files**: Read the full content of each file in scope. Typical candidates:
   - Database schema / model definitions
   - Route handlers / controllers
   - Service / business logic
   - Migrations
   - Validation schemas
   - Auth middleware

3. **Compose the audit bundle**: Create a self-contained markdown file at `docs/security/gemini-audit-bundle-<topic>-<date>.md` containing:

   - **Context section**: What the product does, what features are under audit, auth architecture summary, any previous audit references
   - **Files to Audit**: Each file embedded as a fenced code block with its full path as header. Include the language identifier for syntax highlighting.
   - **Specific Security Questions**: 5-10 targeted questions about potential vulnerabilities in the code under review
   - **Audit Scope**: What to look for (tailor to your stack — examples: auth bypass, IDOR, race conditions, injection, business logic, financial integrity, information disclosure)

   The bundle must be **self-contained** — Gemini has no access to your repo, everything goes in the file.

4. **Launch Gemini**: Run the audit via gemini-cli with a 5-minute timeout:
   ```bash
   cat docs/security/gemini-audit-bundle-<topic>-<date>.md | gemini -p "You are a senior security auditor. Perform a thorough security audit of the code in this bundle. Rate each finding as CRITICAL, HIGH, MEDIUM, LOW, or INFORMATIONAL. Focus on: authorization bypass, IDOR, race conditions, data integrity, information disclosure, input validation, and business logic flaws. Be specific with file paths and line references. Output your findings in structured markdown with: Executive Summary, then findings grouped by severity, each with Rating, Category, File(s), Description, Impact, and Recommendation." -y --model gemini-2.5-pro -o text
   ```

   Customize the `-p` prompt to emphasize concerns specific to your stack (e.g., add "Stripe billing security" for payment code, "SQL injection" for raw queries, "XSS" for frontend code).

5. **Save results**: Save Gemini's output to `docs/security/gemini-audit-<topic>-<date>.md` with a header:
   ```
   # Security Audit: <Topic>
   **Auditor:** Google Gemini 2.5 Pro
   **Date:** <date>
   **Scope:** <what was audited>
   ```
   Followed by Gemini's findings.

6. **Present summary**: Show a findings table to the user:

   | # | Severity | Location | Description |
   |---|----------|----------|-------------|
   | 1 | HIGH     | `path/to/file.ts:42` | Brief description |

## Bundle structure example

```markdown
# Security Audit Bundle: <Feature Name>
**Date:** YYYY-MM-DD
**Scope:** Brief description of what's being audited

## Context
- Product: what it does
- Feature under audit: what changed
- Auth model: how auth works (sessions, API keys, JWT, etc.)
- Previous audits: links if any

## Files to Audit

### File 1: `src/routes/billing.ts`
\```typescript
// full file content here
\```

### File 2: `src/models/user.ts`
\```typescript
// full file content here
\```

## Specific Security Questions
1. Can an unauthenticated user access X?
2. Is there a race condition in Y?
3. Can user A access user B's data via Z?
...

## Audit Scope
Authorization bypass, IDOR, race conditions, input validation,
data integrity, information disclosure, business logic flaws
```

## Notes

- Bundle files should be self-contained — Gemini doesn't have access to the repo
- `-y` = yolo mode (auto-approve tool calls)
- `-o text` = plain text output (not interactive)
- Timeout: 300s (5min) — audits take time
- Keep bundles focused: 5-15 files per audit. Split larger scopes into multiple audits.
- Track previous audits in this skill's "Previous Audits" section (add to your project-level copy)
