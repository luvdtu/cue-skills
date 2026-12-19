---
name: cue-last
description: "Displays the Cue-refined prompt from the previous /cue turn without commentary. Trigger ONLY when the user invokes '/cue-last', '$cue-last', or 'cue: last'."
license: MIT
metadata:
  author: luvdtu
  version: "1.0.2"
  homepage: "https://cueprompt.in"
  tags:
    - prompting
    - prompt-compiler
    - audit
    - workflow
---

# Cue Last

## Purpose

Displays the refined prompt that [Cue](https://cueprompt.in) compiled for the previous `/cue` (or `$cue` on Codex) turn in the current conversation so the user can inspect, audit, or reuse it.

## Prerequisites

- Requires at least one prior `/cue` or `/cue-preview` turn in the current conversation. Zero API keys or external dependencies needed.

## Behavior

- **Verbatim First, Reconstruct Only When Direct:** If the previous run followed `/cue-preview` -> `"go"`, print that exact compiled prompt verbatim from chat history. If it was a direct `/cue` turn (which executes without printing the prompt), reconstruct the compiled prompt (`Goal`, `Context`, `Criteria`, `Output` — omit `Context` if none applied) faithfully from that turn's draft and referenced context.
- **Output Format (Strict):** Output ONLY the refined prompt inside a single fenced `markdown` code block, with **no extra commentary** before or after.
- **Secret Masking & Environment Variables:** Mask any raw secret or token from the draft as `[REDACTED_SECRET]`, reference environment variable names (e.g., `$API_KEY`) instead of literal values, and never print secrets.
- **Validation & Empty State:** If no prior `/cue` turn exists in this conversation, do not fabricate a prompt — briefly reply that there is no previous refined prompt to show.

## Examples

```text
/cue-last
```

Expected response shape:

```markdown
Goal: ...

Context:
- ...

Criteria:
- ...

Output:
- ...
```

## Limitations

- Scoped to the active conversation history; cannot retrieve `/cue` turns from separate or cleared sessions.
- Because direct `/cue` runs intentionally avoid writing temp files or printing the compiled prompt, `/cue-last` reconstructs from in-context history and can drift after context compaction. Use `/cue-preview` whenever you need a guaranteed verbatim audit copy before execution.

## Troubleshooting

- **Error:** Agent reports no previous refined prompt exists.
  **Cause:** No `/cue` turn has been executed yet in the current conversation.
  **Solution:** Run `/cue <your prompt>` first, then invoke `/cue-last` to inspect the compiled prompt.
