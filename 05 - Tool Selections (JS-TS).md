---
tags: [secure-dev-framework]
---

# Tool Selections (JS/TS)

Stack: JavaScript/TypeScript. Project shape: mix of web apps/APIs and libraries/scripts/CLIs. Stack constraints: TanStack Start with React for most web projects, Next.js where required, ShadCN for UI components, hosting on Cloudflare or Vercel.

## Sandbox / container runtime
**Docker Sandboxes**, launched via the standalone **`sbx` CLI** — runs each Claude Code session in a microVM with its own private Docker daemon rather than a shared-kernel container. Stronger isolation than a plain devcontainer, still reasonable setup overhead for solo use.

`sbx` replaced the earlier Docker-Desktop-integrated `docker sandbox` command (deprecated mid-2026) and runs independently of Docker Desktop. Install via `brew install docker/tap/sbx` (macOS), `winget install Docker.sbx` (Windows), or the `docker-sbx` apt package plus KVM group membership (Linux). Because it manages its own microVMs directly against the OS hypervisor, it doesn't care which container runtime is installed for regular work — confirmed compatible alongside **Rancher Desktop**. Free for individual and commercial use; only org-wide policy governance is a paid feature.

**Second profile (2026-08-11):** a Chainguard-based devcontainer sandbox for cases where a devcontainer is specifically the right tool. See [[07 - Devcontainer Sandbox (Chainguard)]].

## Devcontainer base image
**Chainguard's `node` image** (`cgr.dev/chainguard/node`), `-dev` tag — Wolfi-based, cosign-signed, SBOM'd, rebuilt daily. Chosen over a stock `node:*` Docker Hub image for the same tool-provenance reasoning already applied to OSV-Scanner over Trivy: minimal attack surface and a verifiable build chain, not just a marginally smaller image. The `-dev` tag (not the default distroless tag) is required for a devcontainer specifically, since the distroless tag has no shell — see [[07 - Devcontainer Sandbox (Chainguard)]] for the full reasoning. Public Starter image, no Chainguard account needed to pull it.

## Secrets manager / vault
**Infisical**, run locally via Docker. Open source, free tier, self-hostable later without switching tools.

Production sync mechanism:
- Infisical has native **Secret Syncs** to both Vercel and Cloudflare Workers via "App Connections" (a token/OAuth link set up once per platform).
- Vercel: create a Vercel API token → register as an App Connection in Infisical → sync a folder/environment to Vercel's Development/Preview/Production environment variables.
- Cloudflare: connect Infisical to the Cloudflare account → sync targets a specific Workers script, mapped to an Infisical environment.
- **This is a one-way push** (Infisical → destination), not a live reference. Rule: secrets are only ever edited in Infisical, never directly in the Vercel dashboard or via `wrangler secret put` — otherwise they drift until the next sync.
- On Cloudflare specifically: make sure the sync target lands as a **secret** (encrypted, not readable after set), not a plaintext **var** — Cloudflare treats these as different binding types.

## Secret scanning (pre-commit + CI)
- **Gitleaks** in pre-commit — sub-second, offline, blocks on match.
- **TruffleHog** (`--results=verified`) in CI — confirms whether a detected credential is actually live, cutting noise vs. pattern-matching alone.

## SAST
- **CodeQL** (via GitHub Advanced Security, if hosted on GitHub) — cross-file taint analysis.
- **Biome** — Rust-native lint/format, fast enough for every commit; not a dedicated security scanner but part of the baseline.

## DAST (conditional, web/API projects only)
**OWASP ZAP** — free, scriptable, framework-agnostic (works against any HTTP endpoint, so fine for both TanStack Start and Next.js). Run against a preview deployment (Vercel preview URL or Cloudflare preview), not local. Skip entirely for library/CLI-only projects.

## Dependency vulnerability scanning
**OSV-Scanner**, pnpm-lockfile aware. Avoid Trivy for this role — it had two reported supply-chain compromises in March 2026 and several teams have pulled it from CI as a result; Grype is the fallback second scanner if one is ever wanted.

### pnpm anti-worm config (Shai-Hulud-style attacks)
`pnpm-workspace.yaml`:
```yaml
minimumReleaseAge: 10080        # 7 days — only install package versions at least a week old
minimumReleaseAgeStrict: true   # fail the install rather than silently falling back to an older version
blockExoticSubdeps: true        # reject transitive deps pulled from git URLs / arbitrary tarballs
```
`package.json`:
```json
"engines": { "pnpm": ">=11" }
```
Rationale: pnpm 11 (April 2026) made `minimumReleaseAge` (1-day default), `strictDepBuilds`, and `blockExoticSubdeps` on by default; pinning the floor to `>=11` means those apply even without the explicit workspace config. The explicit 7-day override is because compromised packages have historically been pulled within ~2.5–12 hours of publication (Sept 2025 npm attack, Shai-Hulud 2.0) — 7 days gives comfortable margin. Use `minimumReleaseAgeExclude` to name specific packages that need to skip the wait (e.g. a vetted critical hotfix), rather than lowering the global floor.

## SBOM generation
**cdxgen** (OWASP CycloneDX's own generator) — good npm/Node coverage, can sign the SBOM, pairs with OSV-Scanner for scanning the SBOM itself.

## MCP server allowlist
- **Obsidian MCP connection** — already active in this setup, used to write this documentation. Allowlisted.
- No other MCP servers evaluated yet.
- The devcontainer profile's MCP allowlist is configured per project, separately — see [[07 - Devcontainer Sandbox (Chainguard)]].
