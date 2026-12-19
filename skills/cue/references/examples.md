# Cue — Calibration Examples

These examples show the refined specification Cue compiles using its research-backed prompting framework from a rough draft + current chat memory (also what `/cue last` displays when requested). In normal `/cue` runs, Cue executes directly from this spec without printing it.

---

## Example 1: Feature Planning at Chat Start (`/cue <draft>`)

**User types:**
`/cue help me plan a webhook retry system for our billing service`

**Compiled Prompt (shown only if user later runs `/cue last`; `Context` omitted since no prior chat context exists):**
```markdown
Goal:
Design a production-ready webhook delivery and retry architecture for a billing service.

Criteria:
- Define exponential backoff with jitter, a max retry window (suggested default: 72 hours — adjust to your SLA), and dead-letter handling so transient outages recover cleanly without thundering herds.
- Enforce idempotency keys and HMAC signature verification so duplicate deliveries never double-process billing events.
- Include concrete schema tables (`webhook_endpoints`, `webhook_deliveries`) and state transitions (`pending`, `succeeded`, `retrying`, `dead_letter`).
- Keep the plan scannable and directly actionable without generic introductory fluff.

Output:
Deliver the architecture overview, database schema, retry state machine, and failure-handling checklist directly.
```

---

## Example 2: Suffix Trigger + Chat Memory Continuity (`<draft> /cue`)

**Earlier in the same chat:**
User already decided: 6-person backend team, moving cron jobs from Vercel (60s timeout) to Cloudflare Workers.

**User types:**
`write a short engineering RFC for this migration, keep it crisp /cue`

**Compiled Prompt (shown only on `/cue last`):**
```markdown
Goal:
Draft a concise engineering RFC proposing the migration of scheduled jobs from Vercel Cron to Cloudflare Workers Cron Triggers.

Context:
- Audience: 6-person backend engineering team (from earlier chat).
- Driver: Vercel 60s execution timeout limits on background jobs (from earlier chat).

Criteria:
- Open with a 3-sentence Executive Decision block (recommendation, impact, reversible rollback path) so reviewers grasp the proposal immediately.
- Compare Vercel Cron vs. Cloudflare Workers in a compact markdown table covering timeouts, observability, local testing, and cost.
- Include a 3-step rollout plan (shadow run, verification, cutover) with clear rollback triggers.
- Keep total length under 550 words in direct engineering prose free of buzzwords.

Output:
Return only the finished markdown RFC ready to paste into Notion or GitHub.
```

---

## Example 3: Detailed Technical Payload Preservation (`/cue <detailed draft>`)

**User types:**
`/cue our v1 API is GET /v1/events?offset=20&limit=50 and we are switching to cursor pagination GET /v2/events?cursor=eyJ...&limit=50 with v1 sunset on March 1 2027, write the customer migration guide`

**Compiled Prompt (100% of concrete details preserved verbatim):**
```markdown
Goal:
Write a customer-facing API migration guide for moving from v1 offset pagination to v2 cursor pagination before the March 1, 2027 sunset.

Context:
- v1 endpoint: `GET /v1/events?offset=20&limit=50` (sunset: March 1, 2027).
- v2 endpoint: `GET /v2/events?cursor=eyJ...&limit=50`.

Criteria:
- State the breaking change and the March 1, 2027 v1 sunset date prominently in the opening lines.
- Show concrete Before (v1) vs. After (v2) HTTP request and JSON response examples.
- Instruct developers to treat cursors as opaque strings and check `next_cursor: null` / `has_more: false` for end-of-list detection.
- Cover invalid/expired cursor error handling and max `limit` behavior.

Output:
Return only the publishable markdown migration guide with no meta-commentary preamble.
```

---

## Example 4: Missing Required Details -> Placeholder & Gap Check -> Execute

**User types:**
`/cue build auth for my app`

**Step 1 — Framework Gap Check (detects missing required fields):**
- `Context` is missing the tech stack / database.
- `Criteria` is missing the required sign-in methods (e.g., email/password, OAuth, SSO).

**Step 2 — Agent asks concisely in one turn (using native options or plain text):**
1. What is your tech stack and database?
2. Which sign-in methods do you need (e.g., Google OAuth, email/password, magic link)?

**User replies:**
`Next.js App Router + Supabase, Google OAuth only`

**Step 3 — Completed Prompt (executed immediately; shown only if user later runs `/cue last`):**
```markdown
Goal:
Implement Google OAuth authentication for a Next.js App Router application backed by Supabase.

Context:
- Stack: Next.js App Router + Supabase.
- Sign-in method: Google OAuth only.

Criteria:
- Handle OAuth callback exchange, secure HTTP-only session cookies, and server-side route protection cleanly.
- Include error handling for cancelled/failed OAuth callbacks and explicit sign-out cleanup.
- Provide exact environment variables, callback URL configuration, and verification steps.

Output:
Deliver the complete auth implementation files, middleware/route protection, and setup steps directly.
```

---

## Example 5: Small Bug Fix + Root Manifest Auto-Detection (Blast-Radius Scaling)

**Repo root contains `package.json` (`next`, `vitest`, `typescript`). User types:**
`/cue fix the off-by-one bug in src/lib/pagination.ts where page 2 repeats the last item of page 1`

**Compiled Prompt (no redundant stack questions, minimal non-bloated spec, explicit scope + verification):**
```markdown
Goal:
Fix the off-by-one pagination bug in `src/lib/pagination.ts` so page 2 starts immediately after the last item of page 1.

Context:
- Detected from `package.json`: TypeScript + Next.js + Vitest.
- Target file: `src/lib/pagination.ts`.

Criteria:
- Fix the offset/slice calculation without refactoring unrelated files or changing the public function signature.
- Add a focused unit test covering page 1 -> page 2 boundary items and empty/final page edges.

Output:
Apply the minimal patch, run the Vitest suite for pagination, and report the passing test output directly.
```
