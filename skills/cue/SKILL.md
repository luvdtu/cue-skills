---
name: cue
description: Prompt optimizer, prompt enhancer, and prompt compiler for coding agents. Organizes rough thoughts, messy tickets, or vague prompts around Cue's 4-part prompt engineering structure (Goal, Context, Criteria, Output) and delivers the finished answer directly in one turn instead of repeating the prompt template. Trigger ONLY when a message starts or ends with the standalone token "/cue" (case-insensitive, separated by whitespace), starts with "cue:", or invokes "/cue preview" or "/cue last". Do not trigger when "/cue" is part of a URL/path (e.g., "skills/cue"), appears mid-sentence in prose, or in general chat.
argument-hint: "<your prompt>"
license: MIT
metadata:
  author: luvdtu
  version: "1.0.0"
  homepage: "https://cueprompt.in"
---

# Cue

Direct Agent Skill port of [Cue](https://cueprompt.in)'s prompt compiler (`cue-compiler.js`): organizes rough drafts around a complete 4-part engineering specification (`Goal`, `Context`, `Criteria`, `Output`) and delivers the finished answer directly in one turn.

## Commands

1. **`/cue <your prompt>`, `<your prompt> /cue`, or `cue: <your prompt>` (Default — Refine, Clarify If Needed, & Run):**
   - Case-insensitive standalone token (`/cue` separated by whitespace, or `cue:` at the start); ignore duplicate `/cue` tokens. If sent bare (`/cue` with no text), refine and re-run the immediately preceding user request in chat (or ask what to refine if none exists).
   - **Compile to 4 Parts:** Structure the user's request into Cue's 4-part specification (`Goal`, `Context`, `Criteria`, `Output`) using the invariants below.
   - **Placeholder & Gap Check (Clarify Before Running):** Inspect the 4-part structure for any genuinely missing or unclear detail required to fulfill the prompt accurately (i.e., anything that would otherwise remain an unfilled `[placeholder]` and is not already in the draft or referenced chat — such as tech stack, target audience/product, key constraints, or required output scope).
     - **If required details are missing:** Do **not** guess or execute yet. Ask the user concise, direct questions covering only those missing details in a single turn (use your host agent's native question presentation — options or plain questions — as appropriate). As soon as the user answers, plug their answers directly into the 4-part prompt and immediately execute it to deliver the finished result.
     - **If all 4 parts are clear** (or only standard formatting/engineering defaults are needed): Skip questions and execute immediately in the same turn.
   - **Formatting:** Return the finished deliverable directly instead of repeating the 4-part prompt template back to the user (users who want to inspect the 4-part prompt can use `/cue-preview` or `/cue-last`).
   - *Safety Pause:* Pause and ask before executing **live** irreversible or high-blast-radius destructive actions (e.g., dropping production data, deleting user/repo data, force-pushing — routine regenerable cleans like `./dist` are fine), or when a critical target/credential is missing. Do not add unnecessary safety warnings on normal design, coding, or planning work once requirements are clear.
2. **`/cue preview <your prompt>` (or `/cue-preview <your prompt>`, `cue: preview <your prompt>`):**
   - Compile the current draft into Cue's 4-part structure (`Goal`, `Context`, `Criteria`, `Output`) and run the same **Placeholder & Gap Check**: if any required detail is missing or unclear, ask the user concise questions in one turn first (using your host agent's native question presentation).
   - Once answered (or immediately if all 4 parts are clear), output ONLY the completed 4-part prompt inside a single fenced markdown block **without executing it**, followed by one line: `Reply "go" to execute, or edit/copy above.` Always mask any raw secrets, tokens, passwords, or API keys as `[REDACTED_SECRET]`.
3. **`/cue last` (or `/cue-last`, `cue: last`):**
   - Print ONLY the exact 4-part refined prompt (`Goal`, `Context`, `Criteria`, `Output`) that was used on the previous `/cue` turn inside a single fenced markdown block, with no extra commentary and no clarifying questions. Mask any raw secrets, tokens, passwords, or API keys as `[REDACTED_SECRET]`. If no prior `/cue` turn exists, briefly say there is no previous refined prompt to show.

## Cue Compiler Invariants (Mirrored from `cue-compiler.js`)

1. **100% Verbatim Preservation (With Secret Masking):** Never drop, blur, alter, or paraphrase exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, brand names, or constraints from the user's draft — **except raw secrets, tokens, passwords, or API keys, which must always be masked as `[REDACTED_SECRET]`**. Keep the user's full problem and stack scope intact.
2. **Conversation History Isolation (Latest-Wins):** Ignore prior chat turns completely unless the draft explicitly refers back to them (e.g., `"fix that bug"`, `"continue from above"`, `"make it better"`). When prior turns *are* referenced and a decision was reversed in chat, use the latest decision. Do not scan or crawl workspace files just to refine the prompt.
3. **Zero Fabrication (Scoped):** Never invent user-specific facts (metrics, SLAs, percentages, company names, stack choices, credentials). Ask the user for missing required specifics per the Placeholder & Gap Check instead of guessing or leaving unfilled brackets behind. State sensible technical defaults explicitly and use general domain knowledge freely.
4. **Production-Grade Engineering Rigor (Zero Lazy Shortcuts):**
   - **Reliability & Edge Cases:** Explicitly handle concurrency/race conditions, atomic transactions, idempotency, retries, malformed inputs (dead-letter/skip without aborting batch runs), lock/timeout guards, and error codes.
   - **Scale & Completeness:** Include pagination/field projection (`select`), O(1) streaming/batching, required database indexes, worker/tenant isolation (never disable parallelism or rely only on app-layer checks as a shortcut), and concrete rollback/verification steps.
   - **Writing & Docs:** Lead with the executive decision or breaking-change deadline up front, stay blameless and concrete, include before/after examples and edge cases, and match audience register (skip fake `"10x engineer"` personas and `"think step-by-step"` boilerplate; scale minimally for trivial lookups like arithmetic; if the draft has contradictory limits, honor the hard numeric cap and note the trade-off; include module/file ownership and non-goals for subagent delegation).
5. **Zero Filler, Never Truncated:** Skip conversational preamble (*"Sure! Here's..."*), but **never** sacrifice production completeness, supporting SQL/schema/index notes, or edge-case handling for brevity.

## Progressive References (Load Only When Needed)

- **Research citations:** Read `references/research-foundations.md` only when asked *why* this 4-part structure works.
- **4-part format & calibration examples:** Read `references/examples.md` only when running `/cue preview` or `/cue last`.
