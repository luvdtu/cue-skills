---
name: cue
description: "Use on standalone '/cue', '$cue', or 'cue:' for any coding, bug-fix, planning, or writing prompt to compile clear instructions and catch gaps."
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

Lightweight Agent Skill port of [Cue](https://cueprompt.in)'s prompt compiler: turns rough drafts into clear, complete Turn-One instructions, catches blocking gaps before the agent guesses wrong, and cuts multi-turn retries.

## Prerequisites

- Works out of the box in Claude Code, Codex, Cursor, Windsurf, Gemini CLI, OpenCode, and Antigravity with zero API keys or external dependencies.

## Compile & Gap Check

1. **Bounded Context Check:** Before asking stack questions, check top-level manifests (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `tsconfig.json`, `AGENTS.md`, `CLAUDE.md`) and any file path explicitly named in the user's draft. Respect existing `AGENTS.md`/`CLAUDE.md` rules; never recursively crawl the repo.
2. **Apply Cue's Framework:** Structure the draft into `Goal`, `Context` (omit if none applies), `Criteria`, and `Output`.
3. **Gap Check (Only When Blocked):**
   - **Genuinely blocked without guessing** (e.g., `"build auth for my app"` with no stack or auth method): Do not execute yet. Ask 2–3 concise questions in one turn, plug answers in, then proceed.
   - **Clear request or standard planning/design prompt** (e.g., `"plan a webhook retry system"`): Do not interrogate—label sensible technical defaults as `(suggested default)` and proceed immediately.

## Commands

- **`/cue <prompt>`, `<prompt> /cue`, `$cue <prompt>` (Codex), or `cue: <prompt>`:** Run Compile & Gap Check, then execute directly and return only the finished deliverable (no filler preamble). Pause only before live irreversible destructive actions (`DROP TABLE`, `git push --force`).
- **`/cue-preview <prompt>` (`/cue preview`, `$cue-preview`, `cue: preview`):** Run Compile & Gap Check, then output ONLY the completed prompt in one fenced `markdown` block followed by: `Reply "go" to execute, or edit/copy above.`
- **`/cue-last` (`/cue last`, `$cue-last`, `cue: last`):** Output ONLY the previous `/cue` refined prompt in one fenced `markdown` block (verbatim after `/cue-preview` -> `"go"`, or reconstructed from active session context).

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

1. **100% Verbatim & Secret Masking:** Never drop or alter exact paths, code, URLs, numbers, dates, or error codes. Reference `$ENV_VAR` names and mask any pasted raw secret as `[REDACTED_SECRET]`.
2. **Latest-Wins History Isolation:** Ignore unrelated prior turns; if a referenced decision changed, use the latest one.
3. **Requirements vs. Defaults:** Never invent user facts; label Cue-proposed defaults as `(suggested default)`.
4. **Blast-Radius Scaling:**
   - *Small fix:* Minimal patch, no unrelated refactors, focused boundary tests/verification.
   - *Feature/refactor:* Scope/non-goals, edge cases, concrete test/typecheck/build verification.
   - *Backend/data systems:* Apply only relevant items (concurrency, atomic transactions, idempotency, retries/DLQ, timeouts, pagination, indexes, rollback).
   - *Writing/docs:* Lead with the decision/deadline, concrete examples, zero fake `"10x engineer"` personas or `"think step-by-step"` filler.

## Limitations

- Guide-only compiler: refines instructions for the active agent session without external APIs or recursive repo crawling.
- On OpenAI Codex invoke via `$cue` or `cue:`; on Claude Code, Cursor, Windsurf, and Gemini CLI invoke via `/cue` or `cue:`.

## Troubleshooting

- **Does not trigger on `/cue/docs`:** Intentional guard against URL/path false triggers; place `/cue` or `$cue` standalone at start/end.
- **Asks questions before running:** Blocking details were missing; answer in one reply to execute immediately.

## Progressive References

- Read `references/research-foundations.md` only when asked *why* Cue's framework works.
- Read `references/examples.md` only when running `/cue-preview` or `/cue-last`.
