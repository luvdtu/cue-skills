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

On-demand recency-edge scope lock and 300-token Micro-Plan Mode: stops coding agents from guessing silently, over-engineering, faking tests, or burning quota.

## Commands

- **`/cue <prompt>` (or `<prompt> /cue`, `$cue`, `cue:`):** Run Gap Gate, then execute directly. Start immediately with the deliverable—zero preamble, apology, or outro.
- **`/cue-preview <prompt>` (or `/cue preview`, `$cue-preview`):** Display **ONLY** one concise fenced `markdown` block (`Goal`, `Context` if applicable, `Criteria`, `Output`) followed by `Reply "go" to execute, or edit/copy above.`—no other text. Keep stack-agnostic requests stack-agnostic; mark every Cue-proposed choice `(suggested default)`.
- **`/cue-last` (or `/cue last`, `$cue-last`):** Display **ONLY** the previous `/cue` spec in one fenced `markdown` block (or state briefly if none exists in this session).

## Instructions

1. **Protect Quota:** For self-contained prompts, skip repo discovery. If the prompt references the current repo without stating its stack, read only top-level manifests (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `tsconfig.json`, `AGENTS.md`, `CLAUDE.md`) or explicitly named files. Never recursively crawl.
2. **Context-First Gap Gate:** Check the prompt, relevant prior turns (latest decision wins), and top-level manifests first.
   - *Blocked without guessing*—including when asked to fix an existing file/route that is missing from context and unreadable—stop and ask for the missing file or 2–3 sharp questions in one turn. Do not write a speculative rewrite.
   - *Clear or standard request:* Execute immediately. Never put `(suggested default)` inside code comments; list non-obvious assumptions in one short `Assumptions:` line below the code.
3. **Anti-Overengineering & Scope Lock:** Ship the smallest clean solution that solves the ask. Preserve existing signatures and behavior. Do not add unrequested abstractions, wrappers, files, dependencies, or unrelated refactors.
4. **Honest, Safe Verification:**
   - Address only the 1–2 real failure modes/edge cases directly relevant to the task.
   - Add or run concise tests only when fixing/refactoring existing repo code with a known test runner or when asked; for standalone helpers/snippets, give at most a 1-line non-mutating pass/fail check (never run or suggest mutating checks like `EXPLAIN ANALYZE` on writes without `BEGIN; ...; ROLLBACK;`).
   - Never weaken assertions, skip failing tests, or leave `TODO` stubs to claim completion. Always pause before irreversible destructive actions.
5. **Verbatim & Secrets:** Preserve all user-provided literals, URLs, paths, numbers, constraints, and identifiers verbatim. Reference `$ENV_VAR` names and mask pasted secrets as `[REDACTED_SECRET]`. Match the user's language and script.

## Limitations

- Guide-only Markdown skill (zero scripts or external APIs). Read `references/research-foundations.md` or `references/examples.md` only when explicitly needed.

## Troubleshooting

- **Ignored `/cue/docs`:** Intentional path guard; place `/cue` or `$cue` standalone.
- **Paused with questions:** Required file or core decision was missing; reply once to execute.
