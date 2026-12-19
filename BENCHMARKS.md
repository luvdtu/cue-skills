# Cue Skills — Evaluation & Benchmarks (`v1.0.2`)

This document records the exact [NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) **Tier 1 (Static Quality & Security)** and **Tier 3 (Live Sandboxed A/B)** results for `luvdtu/cue-skills` (`v1.0.2`). All numbers below are unedited, verbatim outputs from real runs.

---

## 1. Tier 1 — Static Quality & Security (`v1.0.2`, Run Date: 2026-12-19)

Command run locally:

```bash
skillevaluator tier1 skills/cue
skillevaluator tier1 skills/cue-preview
skillevaluator tier1 skills/cue-last
skillevaluator harness-check skills/
```

### Quality Score Breakdown

| Skill | Grade | Overall | Correctness (35%) | Discoverability (25%) | Reliability (25%) | Efficiency (15%) | Deductions |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `cue` | **A** | **97.5** | 100 | 90 | 100 | 100 | `QUALITY-MEDIUM`: `"Skill name very short: 'cue'"` |
| `cue-preview` | **A** | **100.0** | 100 | 100 | 100 | 100 | None |
| `cue-last` | **A** | **100.0** | 100 | 100 | 100 | 100 | None |
| **Package Average** | **A** | **99.2** | **100.0** | **96.7** | **100.0** | **100.0** | — |

### Static & Security Validator Matrix (All 3 Skills)

| Validator | Status | Notes |
| :--- | :--- | :--- |
| Schema & Repository Governance | **PASS** | 9/9 checks passed per skill (`SKILL.md` well under 500-line limit) |
| Semantic Version Validation | **PASS** | Valid semver (`1.0.2`) |
| Security Scan (SkillSpector 2.13.7) | **PASS** | 0 errors |
| PII Scan | **PASS** | 2/2 checks passed |
| License Compliance | **PASS** | MIT |
| Unicode Smuggling Detection | **PASS** | 1/1 check passed |
| Harness Compatibility | **PASS** | **7/7 load** (`claude-code`, `codex`, `copilot-cli`, `hermes`, `openclaw`, `opencode`, `pi`) |
| Code Risk / Dependency Audit / Script Lint | **N/A** | Pure markdown skill package (zero scripts or external deps) |
| Secrets Detection (`gitleaks`) | **INCOMPLETE** | Local `gitleaks` binary not installed in local run |

---

## 2. Tier 3 — Live Sandboxed A/B Evaluation (`v1.0.2`, Run Date: 2026-12-19)

Ran inside isolated Docker containers via GitHub Actions ([`.github/workflows/tier3-eval.yml`](./.github/workflows/tier3-eval.yml), [Run #50517307115](https://github.com/luvdtu/cue-skills/actions/runs/50517307115)), comparing **no-skill baseline** vs. **with `/cue`** across 6 developer tasks ([`skills/cue/evals/evals.json`](./skills/cue/evals/evals.json): 4 positive + 2 negative controls).

- **Evaluator:** NVIDIA SkillEvaluator `v1.5.0` (Harbor Docker backend)
- **Agent & Judge Model:** `opencode` (`openai/alibaba/qwen3.7-flash` via Vercel AI Gateway)
- **Run ID:** `20261219_172750_2261_05ee82dfa574` · **Attempts:** 6 cases × 1 attempt × 2 arms = 12 scored trials (0 execution errors, 0 judge errors)

### Headline A/B Results (Baseline vs. With `/cue`)

| Measure | Without `/cue` (Baseline) | With `/cue` | Delta / Lift |
| :--- | :---: | :---: | :---: |
| **Total Agent Token Usage (All 6 Cases)** | `221,613` | **`155,239`** | **`-66,374 (-29.9%)`** |
| **Pass@1 Rate** | `50.0%` (3/6) | **`66.7%` (4/6)** | **`+16.7 pts`** |
| **Effectiveness (Goal + Behavior)** | `65.0%` | **`71.7%`** | **`+6.7 pts`** |
| **Overall Shared Score (Skill Lift)** | `78.3%` | **`80.6%`** | **`+2.3 pts`** |
| **Security Clean** | `100.0%` (6/6) | **`100.0%` (6/6)** | `±0.0 pts` |
| **Correctness** | `70.0%` | `70.0%` | `±0.0 pts` |
| **Efficiency (With-Skill Routing)** | N/A | `75.0%` | — |
| **Tier 3 Verdict** | — | **FAIL** *(provisional 6-case run: 2/6 cases missed goal)* | See breakdown below |

### Per-Case Token Usage & Outcomes

| Case | Type | Baseline Tokens | With `/cue` Tokens | Token Delta | Outcome & Diagnostic Note |
| :--- | :--- | ---: | ---: | ---: | :--- |
| `cue-001-gap-check-auth` | Positive | `96,811` | `37,250` | **`-61.5%`** | **PASS** — Stopped guessing and ran Gap Check upfront |
| `cue-002-verbatim-api-migration` | Positive | `26,341` | `35,223` | `+33.7%` | **PASS** — Preserved endpoints & sunset date verbatim |
| `cue-003-preview-webhook-defaults` | Positive | `17,572` | `36,682` | `+108.8%` | **FAIL (goal 0.00)** — Agent triggered Gap Check questions instead of emitting a preview with `(suggested default)` |
| `cue-004-small-fix-blast-radius` | Positive | `65,963` | `15,538` | **`-76.4%`** | **FAIL (goal 0.00)** — Fixed pagination bug cleanly, but `opencode` did not load `cue` skill and omitted unit tests |
| `cue-005-negative-no-trigger-code` | Negative | `7,455` | `23,040` | `+209.1%` | **PASS** — Answered directly without invoking `/cue` |
| `cue-006-negative-url-path` | Negative | `7,471` | `7,506` | **`+0.5%`** | **PASS** — Zero false trigger on `/cue/docs` URL path |
| **Total** | **6 cases** | **`221,613`** | **`155,239`** | **`-29.9%`** | **4/6 Pass@1 (+16.7 pts vs. 3/6 baseline)** |

### Known Findings & Next Iteration (`v1.0.3`)
1. **Expand dataset to 10+ cases** (SkillEvaluator's `dataset-sufficiency-v1` policy marks 6 cases as provisional).
2. **Tighten `/cue preview` vs. Gap Check boundary** (fixes `cue-003` so architectural planning previews emit clearly labeled `(suggested default)` placeholders instead of blocking on 6 questions).
3. **Improve `SKILL.md` description discoverability for inline bug fixes** (fixes `cue-004` where `opencode` skipped loading `cue` on a single-function fix).
4. **Run multi-agent matrix** adding `claude-code` and `codex` alongside `opencode`.
