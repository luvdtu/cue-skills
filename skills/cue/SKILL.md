---
name: cue
description: Research-backed prompt optimizer, enhancer, and compiler for coding agents. Turns rough thoughts, messy tickets, or vague prompts into clear, complete instructions using Cue's research-backed prompting framework, asks if any key detail is missing, and delivers sharper results directly instead of repeating a prompt template. Trigger ONLY when a message starts or ends with the standalone token "/cue" (case-insensitive, separated by whitespace), starts with "cue:", or invokes "/cue preview" or "/cue last". Do not trigger when "/cue" is part of a URL/path (e.g., "skills/cue"), appears mid-sentence in prose, or in general chat.
argument-hint: "<your prompt>"
license: MIT
metadata:
  author: luvdtu
  version: "1.0.0"
  homepage: "https://cueprompt.in"
---

# Cue

Direct Agent Skill port of [Cue](https://cueprompt.in)'s research-backed prompt compiler (`cue-compiler.js`): turns rough drafts into clear, complete specifications (`Goal`, `Context`, `Criteria`, `Output`), checks for missing required details, and delivers sharper results directly.

## Commands

1. **`/cue <your prompt>`, `<your prompt> /cue`, or `cue: <your prompt>` (Default — Refine, Clarify If Needed, & Run):**
   - Case-insensitive standalone token (`/cue` separated by whitespace, or `cue:` at the start); ignore duplicate `/cue` tokens. If sent bare (`/cue` with no text), refine and re-run the immediately preceding user request in chat (or ask what to refine if none exists).
   - **Apply Cue's Framework:** Structure the user's request using Cue's research-backed framework (`Goal`, `Context`, `Criteria`, `Output`) and the invariants below.
   - **Placeholder & Gap Check (Clarify Before Running):** Inspect the structured prompt for any genuinely missing or unclear detail required to fulfill the request accurately (i.e., anything that would otherwise remain an unfilled `[placeholder]` and is not already in the draft or referenced chat — such as tech stack, target audience/product, key constraints, or required output scope).
     - **If required details are missing:** Do **not** guess or execute yet. Ask the user concise, direct questions covering only those missing details in a single turn (use your host agent's native question presentation — options or plain questions — as appropriate). As soon as the user answers, plug their answers directly into the compiled prompt and immediately execute it to deliver the finished result.
     - **If everything required is clear** (or only standard formatting/engineering defaults are needed): Skip questions and execute immediately in the same turn.
   - **Formatting:** Return the finished deliverable directly instead of repeating the compiled prompt back to the user (users who want to inspect the prompt can use `/cue-preview` or `/cue-last`).
   - *Safety Pause:* Pause and ask before executing **live** irreversible or high-blast-radius destructive actions (e.g., dropping production data, deleting user/repo data, force-pushing — routine regenerable cleans like `./dist` are fine), or when a critical target/credential is missing. Do not add unnecessary safety warnings on normal design, coding, or planning work once requirements are clear.
2. **`/cue preview <your prompt>` (or `/cue-preview <your prompt>`, `cue: preview <your prompt>`):**
   - Structure the current draft using Cue's framework (`Goal`, `Context`, `Criteria`, `Output`) and run the same **Placeholder & Gap Check**: if any required detail is missing or unclear, ask the user concise questions in one turn first (using your host agent's native question presentation).
   - Once answered (or immediately if everything required is clear), output ONLY the completed prompt inside a single fenced markdown block **without executing it**, followed by one line: `Reply "go" to execute, or edit/copy above.` Always mask any raw secrets, tokens, passwords, or API keys as `[REDACTED_SECRET]`.
3. **`/cue last` (or `/cue-last`, `cue: last`):**
   - Print ONLY the exact refined prompt (`Goal`, `Context`, `Criteria`, `Output`) that was used on the previous `/cue` turn inside a single fenced markdown block, with no extra commentary and no clarifying questions. Mask any raw secrets, tokens, passwords, or API keys as `[REDACTED_SECRET]`. If no prior `/cue` turn exists, briefly say there is no previous refined prompt to show.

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

- **Research citations:** Read `references/research-foundations.md` only when asked *why* Cue's research-backed framework works.
- **Format & calibration examples:** Read `references/examples.md` only when running `/cue preview` or `/cue last`.
