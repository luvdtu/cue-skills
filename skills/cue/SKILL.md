---
name: cue
description: "Compiles rough prompts into clear, complete instructions and clarifies missing details. Use when the user writes standalone '/cue' or 'cue:'."
argument-hint: "your prompt"
license: MIT
metadata:
  author: luvdtu
  version: "1.0.1"
  homepage: "https://cueprompt.in"
  tags:
    - prompting
    - prompt-compiler
    - productivity
    - workflow
---

# Cue

## Purpose

Direct Agent Skill port of [Cue](https://cueprompt.in)'s research-backed prompt compiler (`cue-compiler.js`): turns rough drafts into clear, complete instructions, checks for missing required details before the AI guesses wrong, and delivers sharper results on the first try.

## Prerequisites

- Works out of the box inside any skill-aware coding agent (Claude Code, Codex, Cursor, OpenCode, Gemini CLI, Antigravity) with zero API keys or external dependencies.

## Compile & Gap Check (Shared by `/cue` and `/cue preview`)

1. **Apply Cue's Framework:** Structure the draft into `Goal`, `Context` (omit if none applies), `Criteria`, and `Output` following the invariants below.
2. **Gap Check (Clarify Before Running):** Inspect for genuinely missing or unclear details required to fulfill the request accurately (anything that would remain an unfilled `[placeholder]` not already in the draft or referenced chat, such as tech stack, target audience/product, key constraints, or output scope).
   - **If required details are missing:** Do **not** guess or execute yet. Ask concise, direct questions covering only those missing details in a single turn (using the host agent's native question UI or plain questions). Once answered, plug the answers into the compiled prompt and proceed immediately.
   - **If everything required is clear** (or only standard defaults are needed): Skip questions and proceed immediately in the same turn.

## Commands

1. **`/cue <prompt>`, `<prompt> /cue`, or `cue: <prompt>` (Default — Refine, Clarify, & Run):**
   - Case-insensitive standalone token; ignore duplicate `/cue` tokens. If sent bare (`/cue` with no text), refine and re-run the immediately preceding user request (or ask what to refine if none exists).
   - Run **Compile & Gap Check**, then execute immediately and return the finished deliverable directly without repeating the compiled prompt (users can inspect it via `/cue-preview` or `/cue-last`).
   - *Safety Pause:* Pause and ask before executing **live** irreversible or high-blast-radius destructive actions (dropping production data, deleting user/repo data, force-pushing; routine regenerable cleans like `./dist` are fine) or when a critical target environment is missing. Skip unnecessary safety warnings on normal coding, design, or planning work.
2. **`/cue preview <prompt>` (or `/cue-preview`, `cue: preview`):**
   - Run **Compile & Gap Check**, then output ONLY the completed prompt inside a single fenced `markdown` block **without executing it**, followed by: `Reply "go" to execute, or edit/copy above.`
3. **`/cue last` (or `/cue-last`, `cue: last`):**
   - Output ONLY the exact refined prompt used on the previous `/cue` turn inside a single fenced `markdown` block, with no commentary or questions (or briefly note if no prior `/cue` turn exists).

## Examples

```text
/cue add rate limiting to our Next.js /api/compile route using sliding window per IP and user
```

```text
/cue preview write a migration postmortem for our team after yesterday's 12-minute Postgres failover
```

```text
/cue last
```

## Cue Compiler Invariants (Mirrored from `cue-compiler.js`)

1. **100% Verbatim Preservation:** Never drop, blur, alter, or paraphrase exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, brand names, or constraints from the draft. Always reference environment variable names (e.g., `$API_KEY`) instead of literal values, and never request live credentials. Keep the full problem and stack scope intact.
2. **Conversation History Isolation (Latest-Wins):** Ignore prior chat turns unless the draft explicitly refers back to them (`"fix that bug"`, `"continue from above"`, `"make it better"`). When referenced and a decision was reversed in chat, use the latest decision. Do not scan or crawl workspace files just to refine the prompt.
3. **Zero Fabrication (Scoped):** Never invent user-specific facts (metrics, SLAs, percentages, company names, or stack choices). Ask via the Gap Check instead of guessing or leaving unfilled brackets. State sensible technical defaults explicitly and use general domain knowledge freely.
4. **Domain-Scoped Rigor (Zero Lazy Shortcuts):**
   - **Backend & Data Systems:** Handle concurrency/race conditions, atomic transactions, idempotency, retries, malformed inputs (dead-letter/skip without aborting batches), lock/timeout guards, error codes, pagination/field projection (`select`), O(1) streaming/batching, required database indexes, worker/tenant isolation (never disable parallelism or rely only on app-layer checks), and concrete rollback/verification steps.
   - **Writing & Docs:** Lead with the executive decision or breaking-change deadline up front, stay blameless and concrete, include before/after examples and edge cases, and match audience register (skip fake `"10x engineer"` personas and `"think step-by-step"` boilerplate; scale minimally for trivial lookups; if limits conflict, honor the hard numeric cap and note the trade-off; include module/file ownership and non-goals for subagent delegation).
5. **Zero Filler, Never Truncated:** Skip conversational preamble (*"Sure! Here's..."*), and never sacrifice production completeness, supporting SQL/schema/index notes, or edge-case handling for brevity.

## Limitations

- Guide-only prompt compiler: refines instructions for the active agent session and does not execute external APIs or modify files on its own outside the host agent's tool loop.
- Does not crawl the entire repository during compilation; reference specific paths or prior turns explicitly if needed.

## Troubleshooting

- **Error:** Skill does not trigger when typing `/cue` inside a URL or prose sentence.
  **Cause:** Intentional guard prevents false triggers on paths like `/cue/docs`.
  **Solution:** Place `/cue` standalone at the start or end of your message, or start with `cue:`.
- **Error:** Agent asks clarifying questions instead of executing immediately.
  **Cause:** The Gap Check detected missing required details that would otherwise require guessing.
  **Solution:** Answer the brief questions in one reply and Cue will plug them in and execute right away.

## Progressive References (Load Only When Needed)

- **Research citations:** Read `references/research-foundations.md` only when asked *why* Cue's research-backed framework works.
- **Format & calibration examples:** Read `references/examples.md` only when running `/cue preview` or `/cue last`.
