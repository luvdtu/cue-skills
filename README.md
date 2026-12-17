# Cue Agent Skill & Plugin (`cue-skills`)

[![NVIDIA SkillEvaluator](https://img.shields.io/badge/NVIDIA%20SkillEvaluator-99.2%2F100%20%C2%B7%20Grade%20A-10B981?style=flat-square)](https://github.com/NVIDIA/SkillEvaluator)
[![Harness Compatibility](https://img.shields.io/badge/Agent%20Harnesses-7%2F7%20Pass-10B981?style=flat-square)](https://github.com/NVIDIA/SkillEvaluator)
[![PII Scan](https://img.shields.io/badge/PII%20Scan-Pass-10B981?style=flat-square)](https://github.com/NVIDIA/SkillEvaluator)
[![skills.sh](https://img.shields.io/badge/skills.sh-luvdtu%2Fcue--skills-0F172A?style=flat-square)](https://skills.sh/luvdtu/cue-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-3B82F6?style=flat-square)](./LICENSE)

**A lightweight prompt optimizer, prompt enhancer, and prompt compiler for any coding agent or CLI.**

Type `/cue <your rough prompt>` (or `<your rough prompt> /cue`) in **Claude Code, Gemini CLI, Antigravity, Codex, Cursor, Windsurf**, or any compatible agent. Cue turns rough ideas into clear, complete instructions using [Cue](https://cueprompt.in)'s research-backed prompting framework, asks if any key detail is missing, and delivers sharper results on the first try.

![Cue /cue-preview terminal demo](./assets/demo.gif)

---

## Why `/cue` Instead of Giant Roleplay Skills?

NVIDIA's [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) benchmarks showed bloated, roleplay-heavy agent skills inflate token burn by **+120.3%** and often score worse than running no skill at all. `luvdtu/cue-skills` (`v1.0.1`) scored **99.2 / 100 (Grade A+)** — **100 Correctness, 100 Reliability, 100 Efficiency** across **7/7 coding agents** *(the only 0.8-point deduction was a static lint note: `"Skill name very short: cue"`).*

| Metric | Giant Roleplay Skill | `luvdtu/cue-skills` (`/cue`) |
| :--- | :--- | :--- |
| **NVIDIA SkillEvaluator** | High bloat & overlap penalties | **99.2 / 100 (Grade A+)** |
| **Token Trajectory** | Up to **+120.3%** token inflation | **100 / 100 Efficiency** (explicit `/cue` trigger only) |
| **Fake Expert Personas** | Paragraphs of `"10x engineer"` fluff | **Zero** theatrical roleplay |
| **Missing Details** | Guesses silently and touches wrong files | **1-round Gap Check** before executing |
| **Paths, Code & Errors** | Frequently paraphrased or dropped | **100% Verbatim Preservation** |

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

## Commands

| Command | What It Does |
| :--- | :--- |
| **`/cue <prompt>`** or **`<prompt> /cue`** | Turns your rough prompt into clear instructions using Cue's research-backed framework, asks concisely only if a required detail is missing, and **executes directly to deliver the finished result**. |
| **`/cue-preview <prompt>`** *(or `/cue preview <prompt>`)* | Refines your current draft using Cue's framework, asks concisely if any required detail is missing, and outputs **only the completed prompt** (with raw secrets masked as `[REDACTED_SECRET]`) without executing it. |
| **`/cue-last`** *(or `/cue last`)* | Prints **only** the exact refined prompt used on your previous `/cue` turn (no questions, no commentary, raw secrets masked as `[REDACTED_SECRET]`). |

*(In agents without slash commands, prefix with `cue:`, `cue: preview`, or `cue: last`.)*

---

## What Cue Actually Does (Rules & Invariants)

Ported directly from Cue's production compiler (`cue-compiler.js`):

1. **100% Verbatim Preservation:** Never drops, blurs, or alters exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, or constraints from your draft.
2. **Conversation History Isolation (Latest-Wins):** Ignores prior chat turns on standalone prompts; pulls only referenced prior turns (using the latest decision if you changed direction) with **zero workspace crawling** during refinement.
3. **Front-Load `Goal`, End-Load `Output`:** Built around the *Lost in the Middle* U-shaped transformer attention curve (Liu et al., Stanford / TACL 2024).
4. **Zero Fake Expert Personas:** Strips `"Act as a world-class 10x engineer"` fluff on coding, math, and analytical tasks (Zheng et al., EMNLP 2024).
5. **Placeholder & Gap Check (Clarify Before Running):** Checks Cue's framework for genuinely missing required details (like tech stack or target audience) before executing, asks concisely in one turn via the host agent, and executes immediately once answered — eliminating the ~39% multi-turn accuracy drop from underspecified first turns (Laban et al., 2025).
6. **Reasoning-Native & Safe:** Skips redundant `"think step-by-step"` boilerplate, pauses before live irreversible destructive actions (like `DROP TABLE` or `git push --force`), and masks raw secrets in `/cue last`.

---

## Examples (`/cue preview`)

### 1. Rough Planning Prompt -> Production Spec
**You type:**
```text
/cue preview plan a webhook retry system for billing
```

**Cue compiles:**
```markdown
Goal:
Design a production-ready webhook delivery and retry architecture for a billing service.

Criteria:
- Define exponential backoff with jitter, a 72-hour max retry window, and dead-letter handling so transient outages recover without thundering herds.
- Enforce idempotency keys and HMAC signature verification so duplicate deliveries never double-process billing events.
- Include concrete database tables (`webhook_endpoints`, `webhook_deliveries`) and state transitions (`pending`, `succeeded`, `retrying`, `dead_letter`).

Output:
Deliver the architecture overview, database schema, retry state machine, and failure-handling checklist directly.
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

*(With normal `/cue`, Cue applies this internally and immediately delivers the finished migration guide in one turn.)*

---

## Want Cue in Browser AI Chats Too?

`cue-skills` covers your terminal and IDE. For **ChatGPT, Claude, Gemini, Perplexity, DeepSeek**, and 10 more native AI websites (zero API keys, 10 free weekly boosts), get the free Chrome extension at **[cueprompt.in](https://cueprompt.in)**.

---

## License

MIT — see [LICENSE](./LICENSE).
