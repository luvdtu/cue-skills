# Cue Agent Skill & Plugin (`cue-skills`)

[![NVIDIA SkillEvaluator](https://img.shields.io/badge/SkillEvaluator%20Tier%201-98.7%2F100%20%C2%B7%20Grade%20A-10B981?style=flat-square)](./BENCHMARKS.md)
[![Tier 3 Live A/B](https://img.shields.io/badge/Tier%203%20A%2FB%20(Qwen)-PASS%20%C2%B7%20100%25%20Pass%401%20(%2B50%20pts)-0EA5E9?style=flat-square)](./BENCHMARKS.md)
[![Harness Compatibility](https://img.shields.io/badge/Agent%20Harnesses-7%2F7%20Pass-10B981?style=flat-square)](./BENCHMARKS.md)
[![PII Scan](https://img.shields.io/badge/PII%20Scan-Pass-10B981?style=flat-square)](./BENCHMARKS.md)
[![skills.sh](https://img.shields.io/badge/skills.sh-luvdtu%2Fcue--skills-0F172A?style=flat-square)](https://skills.sh/luvdtu/cue-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-3B82F6?style=flat-square)](./LICENSE)

**A lightweight prompt optimizer, prompt enhancer, and prompt compiler for any coding agent or CLI.**

Type `/cue <your rough prompt>` (or `$cue <your rough prompt>` in **OpenAI Codex**, or `cue:` anywhere) in **Claude Code, Codex, Gemini CLI, Antigravity, Cursor, Windsurf**, or any compatible agent. Cue turns rough ideas into clear, complete instructions using [Cue](https://cueprompt.in)'s research-backed prompting framework, checks top-level repo files before asking if any key detail is missing, and delivers sharper results on the first try.

![Cue /cue-preview terminal demo](./assets/demo.gif)

---

## Why `/cue` Instead of Giant Roleplay Skills?

NVIDIA's [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) research showed bloated, roleplay-heavy agent skills can inflate token burn by **+120.3%** and often score worse than running no skill at all. `luvdtu/cue-skills` (`v1.0.3`) scored **98.7 / 100 (Grade A)** on **Tier 1 static evaluation** across **7/7 coding agents**, and earned a **`PASS` (6/6)** in our provisional **Tier 3 live Docker A/B benchmark** (`opencode` + `alibaba/qwen3.7-flash`) — lifting **Pass@1 from 50.0% to 100.0% (+50.0 pts)**, **Effectiveness from 65.0% to 98.3% (+33.3 pts)**, and **Overall Skill Lift by +15.6 pts** with **+1.4% overhead** on negative control prompts. See [BENCHMARKS.md](./BENCHMARKS.md) for the full unedited Tier 1 + Tier 3 breakdown.

| Metric | Giant Roleplay Skill | `luvdtu/cue-skills` (`/cue`) |
| :--- | :--- | :--- |
| **SkillEvaluator (Tier 1 Static)** | High bloat & overlap penalties | **98.7 / 100 (Grade A)** — [full report](./BENCHMARKS.md) |
| **Tier 3 Live A/B (Pass@1)** | Flat or negative lift | **50.0% -> 100.0% (`+50.0 pts` · PASS 6/6)** |
| **Tier 3 Live A/B (Skill Lift)** | Negative effectiveness lift | **`+15.6 pts` Overall · `+33.3 pts` Effectiveness · `+13.4 pts` Correctness** |
| **Negative Control Overhead** | Fires on unrelated turns | **`+1.4%`** (zero false triggers on normal prompts & `/cue/docs`) |
| **Fake Expert Personas** | Paragraphs of `"10x engineer"` fluff | **Zero** theatrical roleplay |
| **Missing Details** | Guesses silently or re-asks stack | **Root manifest check + 1-round Gap Check** before executing |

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
| **`/cue` / `$cue`** | Checks top-level repo files (`package.json`, `AGENTS.md`, etc.), structures your draft via Cue's framework, asks concisely only if a required detail is still missing, and **executes directly**. |
| **`/cue-preview` / `$cue-preview`** | Runs the same compile + Gap Check and outputs **only the exact completed prompt** (raw secrets masked as `[REDACTED_SECRET]`) without executing. Reply `"go"` to run it. |
| **`/cue-last` / `$cue-last`** | Outputs **only** the refined prompt from the previous `/cue` turn (prints verbatim if preceded by `/cue-preview` -> `"go"`; reconstructs from active session context on direct `/cue` runs, so use `/cue-preview` when you need a guaranteed audit copy across context compaction). |

> **Works with `CLAUDE.md`, `AGENTS.md`, and `/plan`:** Cue respects your existing project rules and never overrides them. Use `/cue` before planning or coding to eliminate ambiguous requirements up front.

---

## What Cue Actually Does (Rules & Invariants)

Ported directly from Cue's production compiler (`cue-compiler.js`):

1. **100% Verbatim Preservation & Secret Masking:** Never drops, blurs, or alters exact quotes, code snippets, URLs, file paths, numbers, dates, error codes, or constraints from your draft. Masks raw secrets as `[REDACTED_SECRET]` and uses `$ENV_VAR` references.
2. **Root Manifest Check + History Isolation (Latest-Wins):** Checks only top-level repo manifests/instruction files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `AGENTS.md`, `CLAUDE.md`) before asking stack questions—zero recursive repo crawling. Ignores unrelated prior turns unless referenced.
3. **Requirements vs. Suggested Defaults:** Never silently turns an assumed technical default (like a retry window) into a hard user requirement; labels added defaults explicitly as `(suggested default)`.
4. **Blast-Radius Scaling & Dev Guardrails:** Keeps small single-file bug fixes tight (3–5 lines + scope boundary + verification test) instead of dumping distributed-systems checklists onto every edit; applies full backend/data rigor only when the task's blast radius warrants it.
5. **Research-Backed Structure:** Front-loads `Goal` and end-loads `Output` (*Lost in the Middle*, Liu et al., TACL 2024), strips fake `"10x engineer"` personas (Zheng et al., EMNLP 2024), and catches missing details before Turn 1 to avoid the ~39% multi-turn drift drop (Laban et al., 2025).
6. **Reasoning-Native & Safe:** Skips redundant `"think step-by-step"` boilerplate and pauses before live irreversible destructive actions (like `DROP TABLE` or `git push --force`).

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
- Define exponential backoff with jitter, a max retry window (suggested default: 72 hours — adjust to your SLA), and dead-letter handling so transient outages recover without thundering herds.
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
