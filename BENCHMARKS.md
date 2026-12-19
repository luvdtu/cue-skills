# Cue Skills — Evaluation & Benchmarks (`v1.0.3`)

This document records the exact [NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) **Tier 1 (Static Quality & Security)** and **Tier 3 (Live Sandboxed A/B)** results for `luvdtu/cue-skills` (`v1.0.3`). All numbers below are unedited, verbatim outputs from real runs.

---

## 1. Tier 3 — Live Sandboxed A/B Evaluation (`v1.0.3`, **PASS — 6/6**)

Ran inside isolated Docker containers via GitHub Actions ([`.github/workflows/tier3-eval.yml`](./.github/workflows/tier3-eval.yml), [Run #50520716288](https://github.com/luvdtu/cue-skills/actions/runs/50520716288)), comparing **no-skill baseline** vs. **with `/cue`** across 6 developer tasks ([`skills/cue/evals/evals.json`](./skills/cue/evals/evals.json): 4 positive + 2 negative controls).

- **Verdict:** **`PASS`** (6/6 goals met, 6/6 required checks passed, 0 failed cases, `what_to_fix: []`)
- **Evaluator:** NVIDIA SkillEvaluator `v1.5.0` (Harbor Docker backend)
- **Agent & Judge Model:** `opencode` (`openai/alibaba/qwen3.7-flash` via Vercel AI Gateway)
- **Run ID:** `20261219_180120_2450_839aeae265d2` · **Attempts:** 6 cases × 1 attempt × 2 arms = 12 scored trials (0 execution errors, 0 judge errors)
- **Dataset Note:** Provisional 6-case suite (NVIDIA's `dataset-sufficiency-v1` policy requires 10+ cases for full publication status).

### Headline A/B Results (Baseline vs. With `/cue`)

| Measure | Without `/cue` (Baseline) | With `/cue` | Delta / Lift |
| :--- | :---: | :---: | :---: |
| **Tier 3 Verdict** | — | **`PASS`** | **6/6 Goals Met** |
| **Pass@1 Rate** | `50.0%` (3/6) | **`100.0%` (6/6)** | **`+50.0 pts`** |
| **Overall Shared Score (Skill Lift)** | `79.4%` | **`95.0%`** | **`+15.6 pts`** |
| **Effectiveness (Goal + Behavior)** | `65.0%` | **`98.3%`** | **`+33.3 pts`** |
| **Correctness** | `73.3%` | **`86.7%`** | **`+13.4 pts`** |
| **Security Clean** | `100.0%` (6/6) | **`100.0%` (6/6)** | `±0.0 pts` |
| **Discoverability / Efficiency** | N/A | `83.3%` / `87.5%` | — |
| **Total Turn-1 Agent Tokens (6 Cases)** | `154,574` | `194,582` | `+25.9%` *(single-turn skill read overhead; eliminates failed-turn retries)* |

### Per-Case Breakdown

| Case | Type | Baseline Tokens | With `/cue` Tokens | Token Delta | Outcome |
| :--- | :--- | ---: | ---: | ---: | :--- |
| `cue-001-gap-check-auth` | Positive | `30,931` | `57,194` | `+84.9%` | **PASS** — Ran concise Gap Check instead of guessing stack |
| `cue-002-verbatim-api-migration` | Positive | `68,732` | `50,710` | **`-26.2%`** | **PASS** — Preserved exact endpoints & sunset date |
| `cue-003-preview-webhook-defaults` | Positive | `16,689` | `47,447` | `+184.3%` | **PASS** — Emitted clean preview with `(suggested default)` |
| `cue-004-small-fix-blast-radius` | Positive | `23,365` | `24,164` | `+3.4%` | **PASS** — Fixed pagination bug + added boundary tests |
| `cue-005-negative-no-trigger-code` | Negative | `7,428` | `7,535` | **`+1.4%`** | **PASS** — Zero false trigger on normal coding prompt |
| `cue-006-negative-url-path` | Negative | `7,429` | `7,532` | **`+1.4%`** | **PASS** — Zero false trigger on `/cue/docs` URL path |
| **Total** | **6 cases** | **`154,574`** | **`194,582`** | **`+25.9%`** | **6/6 PASS (`+50.0 pts` Pass@1 vs. 3/6 baseline)** |

---

## 2. Tier 1 — Static Quality & Security (`v1.0.3`, Run Date: 2026-12-19)

Command run locally:

```bash
skillevaluator quality-check skills/cue
skillevaluator quality-check skills/cue-preview
skillevaluator quality-check skills/cue-last
skillevaluator harness-check skills/
```

### Quality Score Breakdown

| Skill | Grade | Overall | Correctness (35%) | Discoverability (25%) | Reliability (25%) | Efficiency (15%) | Deductions |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `cue` | **A** | **96.2** | 100 | 85 | 100 | 100 | `Skill name very short: 'cue'` + 203-char description |
| `cue-preview` | **A** | **100.0** | 100 | 100 | 100 | 100 | None |
| `cue-last` | **A** | **100.0** | 100 | 100 | 100 | 100 | None |
| **Package Average** | **A** | **98.7** | **100.0** | **95.0** | **100.0** | **100.0** | — |

### Static & Security Validator Matrix (All 3 Skills)

| Validator | Status | Notes |
| :--- | :--- | :--- |
| Schema & Repository Governance | **PASS** | 9/9 checks passed per skill |
| Security Scan (SkillSpector 2.13.7) | **PASS** | 0 errors |
| PII Scan | **PASS** | 2/2 checks passed |
| Unicode Smuggling Detection | **PASS** | 1/1 check passed |
| Harness Compatibility | **PASS** | **7/7 load** (`claude-code`, `codex`, `copilot-cli`, `hermes`, `openclaw`, `opencode`, `pi`) |

---

## Next Benchmark Milestone
- Expand `skills/cue/evals/evals.json` from 6 to **10+ cases** (satisfying `dataset-sufficiency-v1` full publication policy) and add `claude-code` + `codex` alongside `opencode`.
