---
name: cue
description: Prompt optimizer, prompt enhancer, and prompt compiler for coding agents. Refines rough thoughts, messy tickets, or vague prompts using Cue's 4-part prompt engineering structure (Goal, Context, Criteria, Output), then executes directly in one turn without showing the prompt. Trigger ONLY when a message starts or ends with the standalone token "/cue" (case-insensitive, separated by whitespace), starts with "cue:", or invokes "/cue preview" or "/cue last". Do not trigger when "/cue" is part of a URL/path (e.g., "skills/cue"), appears mid-sentence in prose, or in general chat.
argument-hint: "<your prompt>"
license: MIT
metadata:
  author: luvdtu
  version: "1.0.0"
  homepage: "https://cueprompt.in"
---

# Cue

Direct Agent Skill port of [Cue](https://cueprompt.in)'s prompt compiler (`cue-compiler.js`): silently upgrades rough drafts into a complete 4-part engineering specification and executes immediately in one turn.

## Commands

1. **`/cue <your prompt>`, `<your prompt> /cue`, or `cue: <your prompt>` (Default — One-Shot Refine & Run):**
   - Case-insensitive standalone token (`/cue` separated by whitespace, or `cue:` at the start); ignore duplicate `/cue` tokens. If sent bare (`/cue` with no text), refine and re-run the immediately preceding user request in chat (or ask what to refine if none exists).
   - Apply the Cue Compiler Invariants silently in thought, then **immediately execute and deliver the complete, production-ready result** in the same turn.
   - **CRITICAL:** Do **not** print the internal 4-part prompt or `Goal:` / `Context:` / `Criteria:` / `Output:` headers in your reply. Deliver the finished result directly.
   - *Safety Pause:* Pause and ask before executing **live** irreversible or high-blast-radius destructive actions (e.g., dropping production data, deleting user/repo data, force-pushing — routine regenerable cleans like `./dist` are fine), or when a critical target/credential is missing. Never pause on design, coding, or planning questions.
2. **`/cue preview <your prompt>` (or `cue: preview <your prompt>`):**
   - Output ONLY the optimized 4-part prompt (`Goal`, `Context`, `Criteria`, `Output`) inside a single fenced markdown block without executing it, followed by one line: `Reply "go" to execute, or edit/copy above.`
3. **`/cue last` (or `cue: last`):**
   - Print the 4-part refined prompt (`Goal`, `Context`, `Criteria`, `Output`) for the previous `/cue` turn (reconstructed faithfully from that turn's draft and referenced context if hidden reasoning is not retained) inside a single fenced markdown block, with no extra commentary. Mask any raw secrets/API keys as `[REDACTED_SECRET]`. If no prior `/cue` turn exists, briefly say there is no previous refined prompt to show.

## Cue Compiler Invariants (Mirrored from `cue-compiler.js`)

1. **100% Verbatim Preservation (Zero Information Loss):** Never drop, blur, alter, or paraphrase exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, brand names, or constraints from the user's draft. Keep the user's full problem and stack scope intact.
2. **Conversation History Isolation (Latest-Wins):** Ignore prior chat turns completely unless the draft explicitly refers back to them (e.g., `"fix that bug"`, `"continue from above"`, `"make it better"`). When prior turns *are* referenced and a decision was reversed in chat, use the latest decision. Do not scan or crawl workspace files just to refine the prompt.
3. **Zero Fabrication (Scoped):** Never invent user-specific facts (metrics, SLAs, percentages, company names, credentials). Use `[bracketed placeholders]` for missing user specifics, state sensible technical defaults explicitly, and use general domain knowledge freely.
4. **Production-Grade Engineering Rigor (Zero Lazy Shortcuts):**
   - **Reliability & Edge Cases:** Explicitly handle concurrency/race conditions, atomic transactions, idempotency, retries, malformed inputs (dead-letter/skip without aborting batch runs), lock/timeout guards, and error codes.
   - **Scale & Completeness:** Include pagination/field projection (`select`), O(1) streaming/batching, required database indexes, worker/tenant isolation (never disable parallelism or rely only on app-layer checks as a shortcut), and concrete rollback/verification steps.
   - **Writing & Docs:** Lead with the executive decision or breaking-change deadline up front, stay blameless and concrete, include before/after examples and edge cases, and match audience register (skip fake `"10x engineer"` personas and `"think step-by-step"` boilerplate; scale minimally for trivial lookups like arithmetic; if the draft has contradictory limits, honor the hard numeric cap and note the trade-off; include module/file ownership and non-goals for subagent delegation).
5. **Zero Filler, Never Truncated:** Skip conversational preamble (*"Sure! Here's..."*), but **never** sacrifice production completeness, supporting SQL/schema/index notes, or edge-case handling for brevity.

## Progressive References (Load Only When Needed)

- **Research citations:** Read `references/research-foundations.md` only when asked *why* this 4-part structure works.
- **4-part format & calibration examples:** Read `references/examples.md` only when running `/cue preview` or `/cue last`.
