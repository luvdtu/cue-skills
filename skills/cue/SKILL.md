---
name: cue
description: "ALWAYS use when the user writes standalone '/cue', '$cue', or 'cue:' for any coding, bug-fix, refactor, planning, or writing prompt. Compiles drafts into clear instructions and clarifies missing details."
argument-hint: "your prompt"
license: MIT
metadata:
  author: luvdtu
  version: "1.0.3"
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

1. **Quick Root Context Check (Zero Repo Crawl):** Before asking stack or convention questions, check obvious top-level project files if present (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `tsconfig.json`, `AGENTS.md`, `CLAUDE.md`) to infer the tech stack and existing project rules. Respect existing `AGENTS.md` / `CLAUDE.md` rules without overriding them, and never recursively crawl the repository during refinement.
2. **Apply Cue's Framework:** Structure the draft into `Goal`, `Context` (omit if none applies), `Criteria`, and `Output` following the invariants below.
3. **Gap Check (Clarify Before Running):** Inspect for genuinely missing or unclear details required to fulfill the request accurately (anything that would remain an unfilled `[placeholder]` not already in the draft, top-level project files, or referenced chat, such as tech stack on a build/implementation task, target audience, or output scope).
   - **If execution is genuinely blocked without guessing** (e.g., `"build auth for my app"` with no stack or sign-in method): Do **not** guess or execute yet. Ask concise, direct questions covering only those blocking details in a single turn (max 2–3 questions). Once answered, plug the answers into the compiled prompt and proceed immediately.
   - **If everything required is clear, OR the request is an open-ended design/planning/architecture prompt** (e.g., `"plan a webhook retry system"` where sensible technical defaults apply): Do **not** interrogate the user—skip questions, label any proposed technical defaults as `(suggested default)`, and proceed immediately in the same turn.

## Commands

1. **`/cue <prompt>`, `<prompt> /cue`, `$cue <prompt>` (Codex), or `cue: <prompt>` (Default — Refine, Clarify, & Run):**
   - Case-insensitive standalone token; ignore duplicate tokens. If sent bare (`/cue` or `$cue` with no text), refine and re-run the immediately preceding user request (or ask what to refine if none exists).
   - Run **Compile & Gap Check**, then execute immediately and return the finished deliverable directly without repeating the compiled prompt (use `/cue-preview` for an exact pre-run copy, or `/cue-last` to inspect after).
   - *Safety Pause:* Pause and ask before executing **live** irreversible or high-blast-radius destructive actions (dropping production data, deleting user/repo data, force-pushing; routine regenerable cleans like `./dist` are fine) or when a critical target environment is missing. Skip unnecessary safety warnings on normal coding, design, or planning work.
2. **`/cue preview <prompt>` (or `/cue-preview`, `$cue-preview`, `cue: preview`):**
   - Run **Compile & Gap Check**, then output ONLY the completed prompt inside a single fenced `markdown` block **without executing it**, followed by: `Reply "go" to execute, or edit/copy above.`
3. **`/cue last` (or `/cue-last`, `$cue-last`, `cue: last`):**
   - Output ONLY the refined prompt from the previous `/cue` turn inside a single fenced `markdown` block, with no commentary or questions (prints the exact prompt verbatim if preceded by `/cue-preview` -> `"go"`, or reconstructs from active session context after a direct `/cue` turn).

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

1. **100% Verbatim Preservation & Secret Masking:** Never drop, blur, alter, or paraphrase exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, brand names, or constraints from the draft. Reference environment variable names (e.g., `$API_KEY`) instead of literal values, mask any raw secret pasted in the draft as `[REDACTED_SECRET]`, and never request live credentials.
2. **Conversation History Isolation (Latest-Wins):** Ignore prior chat turns unless the draft explicitly refers back to them (`"fix that bug"`, `"continue from above"`, `"make it better"`). When referenced and a decision was reversed in chat, use the latest decision. Read only top-level repo manifests/instruction files for stack context; do not recursively crawl the workspace during refinement.
3. **Zero Fabrication (Requirements vs. Suggested Defaults):** Never invent user-specific facts (metrics, SLAs, percentages, company names, or stack choices)—ask via the Gap Check instead. When proposing a sensible technical default the user did not specify (e.g., a retry window or timeout), label it explicitly as `(suggested default)` so it is never confused with a hard user requirement.
4. **Blast-Radius Rigor & Dev Guardrails:**
   - **Small fix / single-file edit:** Keep the compiled spec tight (3–5 lines: root cause, target file, non-goal scope boundary, and verification check). Zero architecture boilerplate.
   - **Feature / refactor:** Include scope/non-goals (do not refactor unrelated files or add unrequested dependencies), edge cases, and a concrete verification step (existing test suite, typecheck, or build command).
   - **Backend & Data Systems (scale to task blast radius):** Apply only the items relevant to the change—concurrency/race conditions, atomic transactions, idempotency, retries, malformed inputs (dead-letter/skip without aborting batches), lock/timeout guards, error codes, pagination/field projection (`select`), O(1) streaming/batching, required database indexes, worker/tenant isolation, and concrete rollback/verification steps.
   - **Writing & Docs:** Lead with the executive decision or breaking-change deadline up front, stay blameless and concrete, include before/after examples and edge cases, and match audience register (skip fake `"10x engineer"` personas and `"think step-by-step"` boilerplate; scale minimally for trivial lookups; if limits conflict, honor the hard numeric cap and note the trade-off; include module/file ownership and non-goals for subagent delegation).
5. **Zero Filler, Never Truncated:** Skip conversational preamble (*"Sure! Here's..."*), and never sacrifice production completeness, verification steps, or edge-case handling for brevity.

## Limitations

- Guide-only prompt compiler: refines instructions for the active agent session and does not execute external APIs or modify files on its own outside the host agent's tool loop.
- Checks only top-level project manifests/instruction files during refinement; reference specific nested paths or prior turns explicitly if needed.
- On OpenAI Codex, invoke via `$cue` (or `cue:`); on Claude Code, Gemini CLI, Cursor, and Windsurf, invoke via `/cue` (or `cue:`).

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
