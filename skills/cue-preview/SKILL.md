---
name: cue-preview
description: "Previews Cue's refined prompt using Cue's research-backed prompting framework without executing it. Trigger ONLY on '/cue-preview', '$cue-preview', or when asked to preview a Cue prompt."
argument-hint: "your prompt"
license: MIT
metadata:
  author: luvdtu
  version: "1.0.2"
  homepage: "https://cueprompt.in"
  tags:
    - prompting
    - prompt-compiler
    - preview
    - workflow
---

# Cue Preview

## Purpose

Refines a rough draft using [Cue](https://cueprompt.in)'s research-backed prompting framework (`Goal`, `Context`, `Criteria`, `Output`) and displays the completed prompt for review **without executing it**.

## Prerequisites

- Works out of the box in any skill-aware agent with zero API keys or external dependencies.

## Behavior

- Case-insensitive trigger (`/cue-preview <prompt>`, `<prompt> /cue-preview`, `$cue-preview <prompt>` on Codex, or `cue: preview <prompt>`). If sent bare with no text, refine the immediately preceding user request (or ask what to refine if none exists).
- **Quick Root Context Check:** Before asking stack or convention questions, check obvious top-level project files if present (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `tsconfig.json`, `AGENTS.md`, `CLAUDE.md`) without recursively crawling the repository.
- **Compile & Gap Check:** Structure the draft into `Goal`, `Context` (omit if none applies), `Criteria`, and `Output` following the invariants below, then check for genuinely missing required details (anything that would remain an unfilled `[placeholder]` not already in the draft, top-level project files, or referenced chat).
  - **If required details are missing:** Ask concise, direct questions covering only those missing details in one turn (using the host agent's native question UI or plain questions). Once answered, plug the answers in and display the completed preview.
  - **If everything required is clear** (or only standard defaults are needed): Display the completed preview immediately.
- **Output Format (Strict):** Output ONLY the completed prompt inside a single fenced `markdown` block, followed by:
  `Reply "go" to execute, or edit/copy above.`
- Do **not** execute during `/cue-preview`. If the user replies `"go"` on the next turn, execute the completed prompt immediately.

## Examples

```text
/cue-preview design a 90-day onboarding email sequence for our B2B analytics SaaS
```

```text
/cue-preview refactor checkout webhook handler to guarantee idempotency
```

## Cue Compiler Invariants (Mirrored from `cue-compiler.js`)

1. **100% Verbatim Preservation & Secret Masking:** Never drop, blur, alter, or paraphrase exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, brand names, or constraints. Reference environment variable names (e.g., `$API_KEY`) instead of literal values, mask any raw secret pasted in the draft as `[REDACTED_SECRET]`, and never request live credentials.
2. **Conversation History Isolation (Latest-Wins):** Ignore prior chat turns unless the draft explicitly refers back to them (`"fix that bug"`, `"continue from above"`, `"make it better"`). When referenced and a decision was reversed in chat, use the latest decision. Read only top-level repo manifests/instruction files for stack context; do not recursively crawl the workspace.
3. **Zero Fabrication (Requirements vs. Suggested Defaults):** Never invent user-specific facts (metrics, SLAs, percentages, company names, or stack choices)—ask via the Gap Check instead. Label any proposed technical default explicitly as `(suggested default)`.
4. **Blast-Radius Rigor & Dev Guardrails:**
   - **Small fix / feature:** Scale to task size—include explicit scope/non-goals (no unrequested refactors or deps) and a concrete verification command (tests/typecheck/build).
   - **Backend & Data Systems (when relevant to blast radius):** Handle concurrency/race conditions, atomic transactions, idempotency, retries, malformed inputs, lock/timeout guards, error codes, pagination/field projection (`select`), O(1) streaming/batching, required database indexes, worker/tenant isolation, and rollback/verification steps.
   - **Writing & Docs:** Lead with the executive decision or breaking-change deadline up front, stay blameless and concrete, include before/after examples and edge cases, and match audience register (skip fake `"10x engineer"` personas and `"think step-by-step"` boilerplate).
5. **Zero Filler, Never Truncated:** Keep every section tight, concrete, and directly executable.

## Limitations

- Preview-only: never executes tools, edits files, or runs commands until the user replies `"go"`.

## Troubleshooting

- **Error:** Preview is empty or asks what to refine.
  **Cause:** `/cue-preview` was invoked bare with no prior user request in the session.
  **Solution:** Include your rough draft after `/cue-preview`.
- **Error:** Agent starts executing instead of previewing.
  **Cause:** Triggered `/cue` instead of `/cue-preview`.
  **Solution:** Invoke `/cue-preview <prompt>` or `/cue preview <prompt>` explicitly.
