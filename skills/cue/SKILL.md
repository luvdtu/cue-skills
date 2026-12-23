---
name: cue
description: "Use when the message contains standalone '/cue', '$cue', or 'cue:'. ALWAYS load this skill first before answering any /cue prompt."
argument-hint: "your prompt"
license: MIT
metadata:
  author: luvdtu
  version: "1.1.0"
  homepage: "https://cueprompt.in"
  tags:
    - prompting
    - prompt-compiler
    - productivity
    - workflow
---

# Cue

## Purpose

Lightweight Agent Skill port of [Cue](https://cueprompt.in)'s prompt compiler: turns any rough draft (short or long) into clear, complete Turn-One instructions, catches blocking gaps before the agent guesses wrong, and cuts multi-turn retries.

## Prerequisites

- Works out of the box in Claude Code, Codex, Cursor, Windsurf, Gemini CLI, OpenCode, and Antigravity with zero API keys or external dependencies.

## Instructions

1. **Skip Unnecessary File Reads (Save Tokens):** If the user's draft is already self-contained (inline code, SQL query, API spec, or writing draft), do **not** run file-discovery tool calls. Only check top-level manifests (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `tsconfig.json`, `AGENTS.md`, `CLAUDE.md`) or an explicitly named file path when the prompt refers to the current repo/app and omits the stack. Never recursively crawl the repo.
2. **Apply Cue's Framework:** Structure the draft into `Goal`, `Context` (omit if none applies), `Criteria`, and `Output`.
3. **Gap Check (Only When Blocked):**
   - **Genuinely blocked without guessing** (e.g., `"build auth for my app"` with no stack or auth method): Do not execute yet. Ask 2–3 concise questions in one turn, plug answers in, then proceed.
   - **Clear request or standard planning/design prompt** (e.g., `"plan a webhook retry system"`): Do not interrogate—label sensible technical defaults as `(suggested default)` and proceed immediately.
4. **Deliver Complete Turn-One Output (No Follow-Up Needed):** Start immediately with the finished deliverable—zero filler preamble. Every code fix or refactor **must** include focused unit tests covering boundary/edge cases; every SQL optimization **must** include `EXPLAIN (ANALYZE, BUFFERS)` verification; every doc/migration guide **must** lead with the deadline or decision up front.

## Commands

- **`/cue <prompt>`, `<prompt> /cue`, `$cue <prompt>` (Codex), or `cue: <prompt>`:** Run Compile & Gap Check, then execute directly. Start immediately with the finished deliverable—**zero conversational preamble or outro** (*never* write `"Sure!"`, `"Here is..."`, or tool commentary). Pause only before live irreversible destructive actions (dropping production data or force-pushing).
- **`/cue-preview <prompt>` (`/cue preview`, `$cue-preview`, `cue: preview`):** Run Compile & Gap Check, then display **ONLY** the compiled specification in a single fenced `markdown` block followed immediately by `Reply "go" to execute, or edit/copy above.`—zero text before or after.
- **`/cue-last` (`/cue last`, `$cue-last`, `cue: last`):** Display **ONLY** the previous `/cue` compiled specification in a single fenced `markdown` block (verbatim after `/cue-preview` -> `"go"`, or reconstructed from active session context).

## Examples

```text
/cue fix the off-by-one bug in src/lib/pagination.ts where page 2 repeats the last item of page 1
```

```text
/cue preview plan a webhook retry system for our billing service
```

```text
/cue-last
```

## Invariants

1. **100% Verbatim & Secret Masking:** Never drop or alter exact paths, code, URLs, numbers, dates, or error codes. Reference `$ENV_VAR` names and mask any pasted raw secret or token as `[REDACTED_SECRET]`.
2. **Latest-Wins History Isolation:** Ignore unrelated prior turns; if a referenced decision changed, use the latest one.
3. **Requirements vs. Defaults:** Never invent user facts; label Cue-proposed defaults as `(suggested default)`.
4. **Blast-Radius Scaling & Mandatory Verification:**
   - *Small fix / refactor:* Minimal patch preserving exact signatures and behavior, zero unrelated refactors or deps, **always include focused unit tests** covering boundary/edge cases.
   - *Feature / SQL / backend:* Apply only relevant production rigor (concurrency, atomic transactions, idempotency, retries/DLQ, HMAC verification, timeouts, keyset pagination, explicit column projection, composite indexes, rollback) and **always include a concrete verification step** (test command or `EXPLAIN (ANALYZE, BUFFERS)` for SQL).
   - *Writing / docs:* Lead with the breaking change, deadline, or executive decision in the opening lines, include concrete before/after examples and error cases, zero fake `"10x engineer"` personas or `"think step-by-step"` filler.
5. **Zero Filler Preamble & Mandatory Verification (Final Check):** Never begin a deliverable or preview with conversational fluff—start directly with the finished output. Before finishing any code fix, refactor, or SQL optimization, verify your final response explicitly includes focused unit tests (for code/refactors) or `EXPLAIN (ANALYZE, BUFFERS)` verification (for SQL).
6. **Match User Language:** Always respond, ask gap-check questions, and write compiled specifications in the exact same language and script as the user's prompt (including regional languages or transliterated mixes like Hinglish), unless the user explicitly asks for a different output language.

## Limitations

- Guide-only compiler: refines instructions for the active agent session without external APIs or recursive repo crawling.
- On OpenAI Codex invoke via `$cue` or `cue:`; on Claude Code, Cursor, Windsurf, and Gemini CLI invoke via `/cue` or `cue:`.

## Troubleshooting

- **Does not trigger on `/cue/docs`:** Intentional guard against URL/path false triggers; place `/cue` or `$cue` standalone at start/end.
- **Asks questions before running:** Blocking details were missing; answer in one reply to execute immediately.

## Progressive References

- Read `references/research-foundations.md` only when asked *why* Cue's framework works.
- Read `references/examples.md` only when running `/cue-preview` or `/cue-last`.
