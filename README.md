# Cue Agent Skill & Plugin (`cue-skills`)

[![skills.sh](https://img.shields.io/badge/skills.sh-luvdtu%2Fcue--skills-0F172A?style=flat-square)](https://skills.sh/luvdtu/cue-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-3B82F6?style=flat-square)](./LICENSE)

**An on-demand recency-edge scope lock and 300-token Micro-Plan Mode for any coding agent or CLI.**

Type `/cue <your prompt>` (or `$cue <your prompt>` in **OpenAI Codex**, or `cue:` anywhere) in **Claude Code, Codex, Cursor, Windsurf, OpenCode, Gemini CLI, Antigravity**, or any compatible agent. Plain Markdown only — zero executable scripts, zero API keys, ~470 words.

![Cue /cue-preview terminal demo](./assets/demo.gif)

---

## Why `/cue` Instead of Static Rules Files or Plan Mode?

Keep your repo conventions in `AGENTS.md`, `CLAUDE.md`, or `.cursorrules`. Use `/cue` across **any coding CLI or IDE** when a task is messy, ambiguous, or high-stakes and you want a tight Turn-One execution without burning quota:

| Tool | Best For | Where It Hurts |
| :--- | :--- | :--- |
| **Static Rules** (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`) | Repo conventions | Always-on token tax every turn; rules drift after compaction; no `/preview` command |
| **Native Plan Mode** | Large multi-module architecture | Often burns 30k–50k+ tokens crawling the repo before touching a line |
| **`/cue` & `/cue-preview`** | **Everyday messy prompts, bug fixes, refactors, & quick specs** | **Stays dormant (~30 tokens idle); loads on-demand at the recency edge of context** |

### What `/cue` Does on Every Invocation
1. **Protects Your Quota:** Skips repo discovery on self-contained prompts; reads only top-level manifests (`package.json`, `pyproject.toml`, `CLAUDE.md`, etc.) or explicitly named files when stack context is missing. Never recursively crawls.
2. **Context-First Gap Gate (Not a 10-Turn Interview):** Checks prior turns and top-level manifests first. Only pauses with 2–3 sharp questions in one turn when a required file or core decision is genuinely missing; otherwise ships immediately.
3. **Anti-Overengineering & Scope Lock:** Produces the smallest clean fix that preserves existing signatures and behavior. No unrequested wrappers, abstractions, dependencies, or unrelated refactors.
4. **Honest, Non-Mutating `Verify:` Check:** Ends every code or SQL change with one concise, non-mutating pass/fail check (runs existing repo tests, or gives a 1–3 line self-contained check; wraps write-path DB checks in `BEGIN; ...; ROLLBACK;`). Never scaffolds unrequested test files, never weakens assertions, and pauses before irreversible destructive actions.
5. **300-Token Micro-Plan Mode (`/cue-preview`):** Compiles rough ideas into one clean, editable spec (`Goal`, `Context`, `Criteria`, `Output`) with every Cue-proposed choice clearly marked `(suggested default)`. Reply `"go"` to execute.
6. **100% Verbatim & Secret-Safe:** Preserves every exact path, URL, number, date, and constraint verbatim; masks pasted raw secrets as `[REDACTED_SECRET]` and uses `$ENV_VAR` references.

---

## Install (Pick Your Agent)

### Universal (Claude Code, Antigravity, Cursor, Codex, Windsurf, Copilot, +12 more)
```bash
npx skills add luvdtu/cue-skills
```

### Claude Code Plugin
```bash
claude plugin marketplace add https://github.com/luvdtu/cue-skills
claude plugin install cue
```

### Gemini CLI Extension
```bash
gemini extensions install https://github.com/luvdtu/cue-skills
```

### OpenAI Codex Plugin
```bash
npx skills add luvdtu/cue-skills
# Or load native Codex plugin manifests (.codex-plugin/plugin.json & .agents/plugins/marketplace.json)
```

### Cursor Plugin
```bash
npx skills add luvdtu/cue-skills
# Or clone directly into Cursor's local plugin folder:
git clone https://github.com/luvdtu/cue-skills ~/.cursor/plugins/local/cue
```

---

## Commands & Agent Invocation

| Agent / Harness | Run Directly | Preview Before Running | Inspect Last Prompt |
| :--- | :--- | :--- | :--- |
| **Claude Code, Cursor, Windsurf, Gemini CLI, Antigravity** | `/cue <prompt>` or `<prompt> /cue` | `/cue-preview <prompt>` | `/cue-last` |
| **OpenAI Codex** | `$cue <prompt>` or `cue: <prompt>` | `$cue-preview <prompt>` or `cue: preview <prompt>` | `$cue-last` or `cue: last` |
| **Any other agent** | `cue: <prompt>` | `cue: preview <prompt>` | `cue: last` |

| Command | What It Does |
| :--- | :--- |
| **`/cue` / `$cue`** | Runs the context-first Gap Gate, locks scope, and **executes directly** with zero preamble and one concise `Verify:` check. |
| **`/cue-preview` / `$cue-preview`** | Outputs **only** a single editable fenced `markdown` spec (`Goal`, `Context`, `Criteria`, `Output`) with `(suggested default)` tags — without editing files. Reply `"go"` to run it. |
| **`/cue-last` / `$cue-last`** | Displays **only** the previous `/cue` compiled spec in one fenced `markdown` block. |

---

## Examples (`/cue preview`)

### 1. Rough Planning Prompt -> Clean Micro-Plan
**You type:**
```text
/cue preview plan a webhook retry system for billing
```

**Cue compiles:**
```markdown
Goal:
Design a production-ready webhook delivery and retry architecture for a billing service.

Criteria:
- Define exponential backoff with jitter, a max retry window (suggested default: 72 hours — adjust to your SLA), and dead-letter handling so transient outages recover without thundering herds.
- Enforce idempotency keys and HMAC signature verification (suggested default) so duplicate deliveries never double-process billing events.
- Include concrete state transitions (`pending`, `succeeded`, `retrying`, `dead_letter`) while staying stack-agnostic until the DB/queue is confirmed.

Output:
Deliver the architecture overview, retry state machine, and failure-handling checklist directly.
```

### 2. Detailed Technical Draft -> 100% Verbatim Preservation
**You type:**
```text
/cue preview our v1 API is GET /v1/events?offset=20&limit=50 and we are switching to cursor pagination GET /v2/events?cursor=eyJ...&limit=50 with v1 sunset on March 1 2027, write the customer migration guide
```

**Cue compiles:**
```markdown
Goal:
Write a customer-facing API migration guide for moving from v1 offset pagination to v2 cursor pagination before the March 1, 2027 sunset.

Context:
- v1 endpoint: `GET /v1/events?offset=20&limit=50` (sunset: March 1, 2027).
- v2 endpoint: `GET /v2/events?cursor=eyJ...&limit=50`.

Criteria:
- State the breaking change and the March 1, 2027 v1 sunset date prominently in the opening lines.
- Show concrete Before (v1) vs. After (v2) HTTP request and JSON response examples.
- Instruct developers to treat cursors as opaque strings and check `next_cursor: null` / `has_more: false` for end-of-list detection.
- Cover invalid/expired cursor error handling and max `limit` behavior.

Output:
Return only the publishable markdown migration guide with no meta-commentary preamble.
```

---

## Want Cue in Browser AI Chats Too?

`cue-skills` covers your terminal and IDE. For **ChatGPT, Claude, Gemini, Perplexity, DeepSeek**, and 10 more native AI websites (zero API keys, 10 free weekly boosts), get the free Chrome extension at **[cueprompt.in](https://cueprompt.in)**.

---

## License

MIT — see [LICENSE](./LICENSE).
