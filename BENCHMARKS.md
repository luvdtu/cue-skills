# Cue Skills — Evaluation & Benchmarks (`v1.0.2`)

This document records the exact [NVIDIA SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) output for `luvdtu/cue-skills` (`v1.0.2`), including what was measured and what has not been measured yet.

---

## Scope & Transparency

- **What 99.2 / 100 measures:** **Tier 1 Static Quality & Security Evaluation** (SkillSpector `2.13.7` + Schema Governance + PII Scan + Unicode Smuggling + 7-Harness Compatibility).
- **What it does NOT measure yet:** **Tier 3 Live Sandboxed A/B Trials** (comparing `/cue` vs. bare agent on end-to-end token usage, corrective turns, and implementation error rates). Tier 3 live benchmarks are on the roadmap and will be published in this file once run.

---

## Tier 1 Static Results (`v1.0.2`, Run Date: 2026-12-19)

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
| Secrets Detection (`gitleaks`) | **INCOMPLETE** | Local `gitleaks` binary not installed in this environment |

---

## Next: Tier 3 Live A/B Evaluation Plan

To measure real execution lift rather than static quality alone, the planned Tier 3 suite will benchmark bare coding agents vs. `/cue` on realistic developer tasks (small bug fixes, feature refactors, and backend system design), reporting:
1. Total input + output tokens to passing tests
2. Number of corrective follow-up turns
3. Unrequested file edits / implementation errors
