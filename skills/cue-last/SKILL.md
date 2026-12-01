---
name: cue-last
description: Show the exact 4-part Cue-compiled prompt (Goal, Context, Criteria, Output) used on the previous /cue turn, with raw secrets masked. Trigger ONLY when the user invokes "/cue-last".
license: MIT
metadata:
  author: luvdtu
  version: "1.0.0"
  homepage: "https://cueprompt.in"
---

# Cue Last

Displays the exact 4-part refined prompt (`Goal`, `Context`, `Criteria`, `Output`) that [Cue](https://cueprompt.in) compiled for the previous `/cue` turn in this conversation.

## Behavior

- Reconstruct and print the 4-part refined prompt (`Goal`, `Context`, `Criteria`, `Output` — omit `Context` if none applied) for the most recent `/cue` turn faithfully from that turn's draft and any referenced context.
- **Output Format (Strict):** Output ONLY the 4-part prompt inside a single fenced `markdown` code block, with **no extra commentary** before or after.
- **Secret Masking:** Mask any raw secrets, tokens, passwords, or API keys as `[REDACTED_SECRET]`.
- **No Prior Turn:** If no prior `/cue` turn exists in this conversation, briefly reply that there is no previous refined prompt to show.
