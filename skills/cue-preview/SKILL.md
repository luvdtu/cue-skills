---
name: cue-preview
description: Preview Cue's refined prompt using Cue's research-backed prompting framework for a rough draft without executing it. Trigger ONLY when the user invokes "/cue-preview" or asks to preview a Cue prompt.
argument-hint: "<your prompt>"
license: MIT
metadata:
  author: luvdtu
  version: "1.0.0"
  homepage: "https://cueprompt.in"
---

# Cue Preview

Refines a rough draft using [Cue](https://cueprompt.in)'s research-backed prompting framework (`Goal`, `Context`, `Criteria`, `Output`) and displays the completed prompt for review **without executing it**.

## Behavior

- Case-insensitive trigger (`/cue-preview <your prompt>` or `<your prompt> /cue-preview`). If sent bare (`/cue-preview` with no text), refine the immediately preceding user request in chat (or ask what to refine if none exists).
- **Compile & Gap Check:** Structure the draft using Cue's research-backed framework (`Goal`, `Context`, `Criteria`, `Output`) and the invariants below, then inspect it for any genuinely missing or unclear detail required to complete the prompt accurately (i.e., anything that would otherwise remain an unfilled `[placeholder]` and is not already in the draft or referenced chat — such as tech stack, target audience/product, key constraints, or required output scope).
  - **If required details are missing:** Ask the user concise, direct questions covering only those missing details in a single turn (use your host agent's native question presentation — options or plain questions — as appropriate). Once the user answers, plug their answers directly into the compiled prompt and display the completed preview.
  - **If everything required is clear** (or only standard formatting/engineering defaults are needed): Skip questions and display the completed preview immediately.
- **Output Format (Strict):** Output ONLY the completed prompt (`Goal`, `Context`, `Criteria`, `Output` — omit `Context` if there is no concrete context) inside a single fenced `markdown` code block, followed by exactly one line:
  `Reply "go" to execute, or edit/copy above.`
- **Secret Masking:** Always mask any raw secrets, tokens, passwords, or API keys from the user's draft, answers, or chat as `[REDACTED_SECRET]` before printing the preview.
- Do **not** execute the task during `/cue-preview`. If the user replies `"go"` on the next turn, execute the completed prompt immediately.

## Cue Compiler Invariants (Mirrored from `cue-compiler.js`)

1. **100% Verbatim Preservation (With Secret Masking):** Never drop, blur, alter, or paraphrase exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, brand names, or constraints from the user's draft — **except raw secrets, tokens, passwords, or API keys, which must always be masked as `[REDACTED_SECRET]`**. Keep the user's full problem and stack scope intact.
2. **Conversation History Isolation (Latest-Wins):** Ignore prior chat turns completely unless the draft explicitly refers back to them (e.g., `"fix that bug"`, `"continue from above"`, `"make it better"`). When prior turns *are* referenced and a decision was reversed in chat, use the latest decision. Do not scan or crawl workspace files just to refine the prompt.
3. **Zero Fabrication (Scoped):** Never invent user-specific facts (metrics, SLAs, percentages, company names, stack choices, credentials). Ask the user for missing required specifics per the Compile & Gap Check instead of guessing or leaving unfilled brackets behind. State sensible technical defaults explicitly and use general domain knowledge freely.
4. **Production-Grade Engineering Rigor (Zero Lazy Shortcuts):**
   - **Reliability & Edge Cases:** Explicitly handle concurrency/race conditions, atomic transactions, idempotency, retries, malformed inputs (dead-letter/skip without aborting batch runs), lock/timeout guards, and error codes.
   - **Scale & Completeness:** Include pagination/field projection (`select`), O(1) streaming/batching, required database indexes, worker/tenant isolation, and concrete rollback/verification steps.
   - **Writing & Docs:** Lead with the executive decision or breaking-change deadline up front, stay blameless and concrete, include before/after examples and edge cases, and match audience register (skip fake `"10x engineer"` personas and `"think step-by-step"` boilerplate).
5. **Zero Filler, Never Truncated:** Keep every section tight, concrete, and directly executable.
