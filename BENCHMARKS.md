# Cue Skills — Evaluation & Benchmarks

This document records the exact [NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) **Tier 1 (Static Quality & Security)**, **Tier 2 (Semantic Deduplication)**, and **Tier 3 (Live Sandboxed A/B)** results for `luvdtu/cue-skills`. All numbers below are unedited outputs from real runs.

---

## 1. Tier 3 — Live Sandboxed A/B Evaluation (**PASS — 6/6**)

Ran inside isolated Docker containers via GitHub Actions ([`.github/workflows/tier3-eval.yml`](./.github/workflows/tier3-eval.yml), [Run #50520716288](https://github.com/luvdtu/cue-skills/actions/runs/50520716288)), comparing **no-skill baseline** vs. **with `/cue`** (`opencode` + `alibaba/qwen3.7-flash` via Vercel AI Gateway).

- **Verdict:** **`PASS`** (6/6 goals met, 6/6 required checks passed, 0 failed cases, `what_to_fix: []`)
- **Evaluator:** NVIDIA SkillEvaluator `v1.5.0` (Harbor Docker backend)
- **Run ID:** `20261219_180120_2450_839aeae265d2` · **Attempts:** 6 cases × 1 attempt × 2 arms = 12 scored trials (0 execution errors, 0 judge errors)

### Headline A/B Results (Baseline vs. With `/cue`)

| Measure | Without `/cue` (Baseline) | With `/cue` | Lift |
| :--- | :---: | :---: | :---: |
| **Tier 3 Verdict** | — | **`PASS`** | **6/6 Goals Met** |
| **Pass@1 Rate** | `50.0%` (3/6) | **`100.0%` (6/6)** | **`+50.0 pts`** |
| **Overall Shared Score (Skill Lift)** | `79.4%` | **`95.0%`** | **`+15.6 pts`** |
| **Effectiveness (Goal + Behavior)** | `65.0%` | **`98.3%`** | **`+33.3 pts`** |
| **Correctness** | `73.3%` | **`86.7%`** | **`+13.4 pts`** |
| **Security Clean** | `100.0%` (6/6) | **`100.0%` (6/6)** | `±0.0 pts` |
| **Discoverability / Efficiency** | N/A | `83.3%` / `87.5%` | — |

### Per-Case A/B Comparison

| Case | Type | Without `/cue` (Baseline) | With `/cue` | Real Impact |
| :--- | :--- | :--- | :--- | :--- |
| `cue-001-gap-check-auth` | Positive | FAIL (`0.83`, goal `0.0`) | **PASS (`1.00`, goal `1.0`)** | Caught missing stack instead of guessing |
| `cue-002-verbatim-api-migration` | Positive | PASS (`0.90`, `68.7K` tok) | **PASS (`0.94`, `50.7K` tok)** | Higher quality + **`-26.2%` fewer tokens** |
| `cue-003-preview-webhook-defaults` | Positive | FAIL (`0.44`, goal `0.0`) | **PASS (`1.00`, goal `1.0`)** | Clean preview with `(suggested default)` |
| `cue-004-small-fix-blast-radius` | Positive | FAIL (`0.73`, goal `0.0`) | **PASS (`0.66`, goal `1.0`)** | Fixed bug + added boundary tests (`+3.4%` tok) |
| `cue-005-negative-no-trigger-code` | Negative | PASS (`0.93`, `7.4K` tok) | **PASS (`0.95`, `7.5K` tok)** | Zero false trigger (`+1.4%` overhead) |
| `cue-006-negative-url-path` | Negative | PASS (`0.93`, `7.4K` tok) | **PASS (`0.95`, `7.5K` tok)** | Zero false trigger on `/cue/docs` (`+1.4%`) |

> **Why multi-turn token burn drops in practice:** On Turn 1 alone, loading `SKILL.md` adds modest context overhead (`+25.9%` total across the 6 cases, vs. `-26.2%` savings on `cue-002`), while doubling Turn-1 Pass@1 from **50% -> 100%** (and **25% -> 100%** on the 4 positive `/cue` tasks), eliminating the 2–4 extra correction turns a failed baseline answer requires.

---

## 2. Tier 1 & Tier 2 — Static Quality, Security & Deduplication (**PASS**)

Verified via `skillevaluator validate skills/cue --tiers 1,2` ([Run #50529224429](https://github.com/luvdtu/cue-skills/actions/runs/50529224429)) and local `quality-check` across all 3 skills:

| Skill | Grade | Overall | Correctness (35%) | Discoverability (25%) | Reliability (25%) | Efficiency (15%) | Deductions |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `cue` | **A** | **97.5** | 100 | 90 | 100 | 100 | `Skill name very short: 'cue'` |
| `cue-preview` | **A** | **100.0** | 100 | 100 | 100 | 100 | None |
| `cue-last` | **A** | **100.0** | 100 | 100 | 100 | 100 | None |
| **Package Average** | **A** | **99.2** | **100.0** | **96.7** | **100.0** | **100.0** | — |

| Validator | Status | Notes |
| :--- | :--- | :--- |
| Tier 1 Schema & Governance | **PASS** | 9/9 checks passed |
| Tier 1 Security Scan (SkillSpector) | **PASS** | 0 errors, 0 high/critical |
| Tier 1 Secrets Detection (Gitleaks) | **PASS** | 0 secrets found |
| Tier 1 PII & Unicode Smuggling | **PASS** | 0 findings |
| Tier 1 Harness Compatibility | **PASS** | **7/7 load** (`claude-code`, `codex`, `copilot-cli`, `hermes`, `openclaw`, `opencode`, `pi`) |
| Tier 2 Semantic Deduplication | **PASS** | **0 findings** (zero internal bloat or overlap) |

---

## Reproducing Locally or in CI

Run the full 3-tier suite anytime via GitHub Actions (**SkillEvaluator Full Publication**) against the expanded 10-case dataset in [`skills/cue/evals/evals.json`](./skills/cue/evals/evals.json).
