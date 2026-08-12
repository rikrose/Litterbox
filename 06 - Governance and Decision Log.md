---
tags: [secure-dev-framework]
---

# Governance and Decision Log

All decisions for the Secure Dev Framework are documented here as they're made, in addition to living in the relevant topic page.

## Decision log

**2026-07-29 — Threat model scope**
Defending against supply-chain compromise, credential leakage, and unintended Claude actions (not limited to destructive ones). Destructive-but-sandboxed actions are explicitly out of scope, since Claude has no access outside its sandbox.

**2026-07-29 — No compliance target**
None currently. SBOM generation is a bonus, not a requirement.

**2026-07-29 — Context**
Built for solo side projects; secondary goal of understanding what changes at multi-team monorepo scale.

**2026-07-29 — .env policy**
No `.env` files. Secrets injected as env vars at process start from a vault; nothing persisted to disk.

**2026-07-29 — Secrets manager required**
Use a vault/secrets manager. Pre-commit and CI both block on committed secrets.

**2026-07-29 — SAST/DAST timing**
Both run in pre-commit and PR checks, with pre-commit scoped to high-confidence/fast rules only. Merge-blocking severity thresholds proposed as defaults (see [[04 - CICD Gates]]) — not yet confirmed as final.

**2026-07-29 — Claude excluded from CI**
Claude must not run in CI, so CI checks don't depend on trusting Claude's own output.

**2026-07-29 — Stack**
JavaScript/TypeScript primary. Project mix includes both web apps/APIs and libraries/scripts/CLIs — DAST tooling should be conditional, not universal.

## Open questions
- Exact SAST/DAST severity thresholds for blocking vs. warning.
- Grace period for non-blocking dependency vulnerability backlog.
- Container/sandbox runtime choice.
- Vault/secrets manager choice.
- MCP server allowlist contents.
- Concrete tool picks for [[05 - Tool Selections (JS-TS)]].

**2026-07-29 — Full tool shortlist confirmed**
Sandbox: Docker sandbox templates (microVM). Secrets manager: Infisical (local Docker, synced to Vercel/Cloudflare via Secret Syncs). Secret scanning: Gitleaks (pre-commit) + TruffleHog verified (CI). SAST: CodeQL + Biome. Dependency scanning: OSV-Scanner (pnpm) + pnpm 11 supply-chain config (minimumReleaseAge, blockExoticSubdeps). SBOM: cdxgen. DAST: OWASP ZAP, conditional on project having a web/API surface. Full detail in [[05 - Tool Selections (JS-TS)]].

**2026-07-29 — MCP allowlist: Obsidian**
Obsidian MCP connection allowlisted — it's already active and is what's writing this documentation. No other MCP servers evaluated yet.

## Open questions (updated)
- Exact SAST/DAST severity thresholds for blocking vs. warning.
- Grace period for non-blocking dependency vulnerability backlog.
- Whether to evaluate additional MCP servers (none proposed yet beyond Obsidian).

**2026-07-29 — CI/CD gate thresholds confirmed (first pass)**
Pre-commit: Gitleaks (block) + Biome lint (block). CI: Gitleaks + TruffleHog verified (block), CodeQL (block critical/high, warn medium/low), OSV-Scanner (block critical/high-with-fix or newly-introduced regardless of severity; warn+track otherwise), cdxgen (never blocks), ZAP for web/API projects only (block High/High, warn Medium). Grace period: 30 days for tracked medium findings, none for newly-introduced deps, immediate escalation on upward re-scoring, weekly re-scan of main. Full detail in [[04 - CICD Gates]].

## Open questions (updated)
- Whether to evaluate additional MCP servers (none proposed yet beyond Obsidian).
- Revisit CI/CD thresholds once real projects produce false-positive/false-negative signal.

**2026-07-29 — Starter template scaffolded**
Built `secure-dev-template` — a droppable repo scaffold implementing all decisions above as real config: `pnpm-workspace.yaml` (supply-chain hardening), `biome.json`, `.gitleaks.toml`, `.husky/pre-commit` (fast-tier gates), `.github/workflows/ci.yml` (full PR gate matching the [[04 - CI/CD Gates]] table, including a working `osv-policy.mjs` blocking-logic script and lockfile diff for "newly introduced dependency" detection), `.github/workflows/weekly-rescan.yml` (grace-period backlog), `scripts/claude-sandbox.sh` (Docker Sandbox launch wrapped with `infisical run` for secret injection), and a Dockerfile fallback for environments without Docker Desktop Sandboxes. Delivered as a zip; not yet stored as a file in the vault itself (code lives in git, not Obsidian).

Known gaps carried into the template's own README as TODOs: DAST job is a stub pending a real preview-deployment URL; `docker sandbox` CLI flags should be re-verified against current Docker docs before first real use, since the feature is new.

**2026-08-02 — Docker Sandbox tooling: migrated to `sbx` CLI, Rancher Desktop confirmed compatible**
Resolved the known gap flagged in the previous entry: `docker sandbox` (the Docker-Desktop-integrated command originally used in `scripts/claude-sandbox.sh`) is now deprecated by Docker. It's superseded by a standalone `sbx` CLI that explicitly doesn't require Docker Desktop — each sandbox is a self-contained microVM (native virtualization: Hyper-V / virtualization.framework / KVM) with its own embedded Docker daemon, independent of whatever container runtime is installed for regular work.

Practical implications:
- `scripts/claude-sandbox.sh` updated to call `sbx run claude` (still wrapped in `infisical run`) instead of `docker sandbox run claude`.
- Confirms **Rancher Desktop is safe to use as the everyday container runtime** — `sbx` doesn't conflict with it, since it never touches the host's container engine.
- Linux is now properly supported (`sbx` + KVM group membership), not just a fallback-Dockerfile case. The fallback Dockerfile is kept as a backstop for hosts without virtualization access (e.g. nested-VM CI runners, some cloud dev boxes) but is no longer the primary Linux path.
- Free for individual/commercial use; only org-wide policy governance is paid, which isn't relevant at solo scale.

Updated [[02 - Claude Code Control Surface]] and [[05 - Tool Selections (JS-TS)]] accordingly.

**2026-08-11 — Second sandbox profile: Chainguard-based devcontainer**
Added a devcontainer-based Claude Code sandbox as a second profile alongside the `sbx` microVM sandbox, for cases where a devcontainer is specifically the right tool (editor-integrated, easy to share via git). Requirements: disk access restricted to one configurable subdirectory (not the whole repo, and not the "no host access" microVM guarantee `sbx` gives — a different, narrower-scope trade-off), a per-project configurable MCP allowlist, open web access, no secrets anywhere in the container, Dev Containers spec, Chainguard base image.

Key decisions:
- **Base image:** `cgr.dev/chainguard/node:latest-dev`, not the default distroless tag — the distroless tag has no shell, which breaks the VS Code terminal and Claude Code's Bash tool outright. The `-dev` variant is the correct choice for an interactive devcontainer, not a compromise; the usual multi-stage-to-distroless Chainguard pattern doesn't apply since nothing built here ships to production.
- **Disk restriction:** implemented by overriding the devcontainer's default full-repo mount with a `workspaceMount` bound to one configurable subdirectory only (default `claude-workspace/`). `.git` is deliberately not mounted by default, so git commands don't work unless a project opts in via a commented-out mount — opting in also widens Claude's access to the whole repo's history, not just the restricted subdirectory.
- **MCP allowlist:** `.mcp.json` lives inside the mounted subdirectory, since Claude Code resolves project-scoped config relative to its own workspace root, not the true repo root. Starts empty; populated via `claude mcp add --scope project` or the bootstrap script's `--mcp-config` flag.
- **Secrets:** Infisical is not installed or invoked in this profile at all — a different approach than the injection-at-runtime pattern used for `sbx`. `postCreate.sh` runs a defense-in-depth scan for leaked secret env vars/files on every container creation.
- **Network:** left open (Docker's default bridge), not allowlisted — differs from Anthropic's own reference devcontainer, which default-denies egress behind a firewall. Deliberate: open web access was a stated requirement, and there are no secrets in the container to protect from exfiltration.
- **Existing-repo handling:** the bootstrap script adds the sandbox as a named alternate devcontainer configuration (`.devcontainer/claude-sandbox/`) when a repo already has a different `.devcontainer/devcontainer.json`, rather than overwriting it — VS Code's Dev Containers picker supports choosing between named configurations.

Delivered as a toolkit of files (artifact), not duplicated as text in this vault — same handling as the `secure-dev-template` scaffold (2026-07-29 entry above), not the same handling as the short `claude-sandbox.sh` / `.ps1` launcher scripts that do have reference copies under `scripts/`. Bootstrap script (`bootstrap-claude-devcontainer.sh`) tested end to end: new repo, existing repo with no devcontainer, existing repo with a different existing devcontainer, idempotent re-run with and without `--force`, `--dry-run`, `--mcp-config`. The Dockerfile was not build-tested (no Docker/network access available while generating this) and the PowerShell equivalent was not run through an interpreter — both carried forward as open items below.

New pages: [[07 - Devcontainer Sandbox (Chainguard)]], [[Getting Started - Devcontainer Sandbox]].

## Open questions (updated)
- Whether to evaluate additional MCP servers (none proposed yet beyond Obsidian).
- Revisit CI/CD thresholds once real projects produce false-positive/false-negative signal.
- Chainguard `node:latest-dev` and its `apk add` package list haven't been build-tested — verify before first real use of the devcontainer sandbox.
- Whether to layer a default-deny network allowlist onto the devcontainer profile later, especially if it's ever run unattended with `--dangerously-skip-permissions`.
- `bootstrap-claude-devcontainer.ps1` hasn't been run through a PowerShell interpreter — verify before relying on it, same caveat as the existing `claude-sandbox.ps1`.
