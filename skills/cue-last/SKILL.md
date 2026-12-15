---
name: cue-last
description: "Displays the exact Cue-refined prompt used on the previous /cue turn without commentary. Trigger ONLY when the user invokes '/cue-last'."
license: MIT
metadata:
  author: luvdtu
  version: "1.0.1"
  homepage: "https://cueprompt.in"
  tags:
    - prompting
    - prompt-compiler
    - audit
    - workflow
---

# Cue Last

## Purpose

Displays the exact refined prompt that [Cue](https://cueprompt.in) compiled for the previous `/cue` turn in the current conversation so the user can inspect, audit, or reuse it.

## Prerequisites

- Requires at least one prior `/cue` turn in the current conversation. Zero API keys or external dependencies needed.

## Behavior

- Reconstruct and print the exact refined prompt (`Goal`, `Context`, `Criteria`, `Output` — omit `Context` if none applied) for the most recent `/cue` turn faithfully from that turn's draft and any referenced context.
- **Output Format (Strict):** Output ONLY the refined prompt inside a single fenced `markdown` code block, with **no extra commentary** before or after.
- **Environment Variable Practice:** Reference environment variable names (e.g., `$API_KEY`) instead of literal values, and never print secrets.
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

## Troubleshooting

- **Error:** Agent reports no previous refined prompt exists.
  **Cause:** No `/cue` turn has been executed yet in the current conversation.
  **Solution:** Run `/cue <your prompt>` first, then invoke `/cue-last` to inspect the compiled prompt.
