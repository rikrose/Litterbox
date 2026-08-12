---
tags: [secure-dev-framework]
---

# CI/CD Gates

## Ground rule
**Claude does not run in CI.** CI/CD checks exist so we don't have to trust Claude's own work — Claude being involved in checking it would defeat the purpose.

## Pre-commit (fast tier only)
| Check | Behavior |
|---|---|
| Gitleaks | **Block** — any match |
| Biome (lint + format) | **Block** on lint errors; formatting auto-fixed, not blocking |

CodeQL is CI-only — it needs a fuller build/index step and is too slow to run per-commit without killing the workflow.

## PR / CI (full tier)
| Check | Behavior |
|---|---|
| Gitleaks + TruffleHog (verified) | **Block** — defense in depth against a bypassed pre-commit hook |
| CodeQL | **Block** on `critical`/`high` security-severity alerts. **Warn** on `medium`/`low`. |
| OSV-Scanner | **Block** if: (a) `critical`/`high` severity **and** a fix version exists, or (b) the vulnerable package is **newly introduced** by this PR, regardless of severity. **Warn + track** everything else (medium/low, or no fix available yet). |
| cdxgen (SBOM) | Always runs, **never blocks** — artifact generation, not a gate. |
| OWASP ZAP | Web/API projects only, run against the PR's preview deployment. **Block** on `High` risk + `High` confidence. **Warn** on `Medium`. `Low`/`Informational` logged only. |

## Grace period for tracked (non-blocking) findings
- **30 days** for medium-severity OSV-Scanner findings before they escalate from "tracked backlog" to blocking on the next PR touching that dependency.
- **No grace period for newly-introduced vulnerable dependencies** — those block immediately regardless of severity.
- If a tracked finding's severity is **re-scored upward** during the grace period (exploit published, CVSS revised), it escalates to blocking immediately, independent of the 30-day clock.
- Scheduled **weekly re-scan of `main`** (not just PRs) keeps the backlog current between PRs.

## Status
First-pass thresholds confirmed 2026-07-29. Revisit once real projects generate false-positive/false-negative signal.
