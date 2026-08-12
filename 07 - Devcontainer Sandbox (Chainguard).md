---
tags: [secure-dev-framework]
---

# Devcontainer Sandbox (Chainguard)

A second Claude Code sandbox profile, alongside the `sbx`-based microVM sandbox in [[02 - Claude Code Control Surface]]. This one is for when a devcontainer specifically is the right tool — editor-integrated, shareable via git, good for narrowly-scoped work — not a replacement for `sbx`.

## Why a second profile
`sbx` gives stronger isolation (microVM, own kernel, no host filesystem access at all) and stays the default for open-ended agent work. This profile trades some of that isolation for devcontainer conveniences (VS Code integration, `.devcontainer/` checked into the repo) in exchange for tighter *scoping*: Claude is restricted to a single subdirectory rather than a whole repo, and the secrets question is sidestepped entirely rather than solved with injection.

## Requirements this profile satisfies
- Disk access restricted to one configurable subdirectory of the repo — not the whole repo, not the host.
- A configurable, per-project MCP server allowlist.
- Open web access (WebSearch, WebFetch, HTTP MCP servers).
- No secrets available anywhere in the container.
- Runs as a Dev Containers–spec devcontainer.
- Base image is Chainguard (Wolfi-based, signed, SBOM'd, daily-rebuilt).

## Disk restriction
A devcontainer's default behavior bind-mounts the *entire* repo folder as the workspace. This profile overrides that: `workspaceMount` in `devcontainer.json` binds only `<repo>/<workspace-subdir>` (default `claude-workspace/`, configurable per project) to `/workspace`. Nothing else on the host — not the rest of the repo, not `.git`, not the home directory, not other projects — is reachable from inside the container.

Trade-off: `.git` isn't visible by default, so git commands don't work from inside the sandbox. There's a commented-out mount in the template to bind `.git` back in for projects that need Claude to commit from inside this sandbox — doing so also hands Claude the full repo history, a deliberate widening of the boundary, not a default.

## MCP allowlist
`.mcp.json` (Claude Code's project-scoped MCP config) lives *inside* the mounted subdirectory, not at the true repo root — Claude Code resolves it relative to its own workspace root, which is the restricted subdirectory once the container is running. Default is an empty allowlist (`{"mcpServers": {}}`); add servers with `claude mcp add --scope project` from inside the container, or seed a ready-made config via the bootstrap script's `--mcp-config` flag.

Same allowlist principle as [[02 - Claude Code Control Surface]] — sandboxing Bash doesn't sandbox MCP tool calls, so the server list itself is the control.

## No secrets
Infisical is deliberately not installed or invoked anywhere in this devcontainer — no `infisical run` wrapper, no token in `containerEnv`. `postCreate.sh` runs a defense-in-depth check on container creation and warns loudly if a known secret env var or `.env`-style file shows up anyway. This profile is for work that doesn't need real credentials; a task that needs them belongs in the `sbx` + Infisical profile, not this one.

## Network
Left open (Docker's default bridge network) rather than default-deny — the one place this profile is deliberately *less* restrictive than Anthropic's own reference devcontainer, which ships a default-deny iptables firewall (`init-firewall.sh`). Open egress is a stated requirement here; since there are no secrets in the container to exfiltrate, the main thing a default-deny allowlist would buy is protection against a compromised dependency phoning home — worth revisiting if this profile ever runs `--dangerously-skip-permissions` unattended for long stretches. Anthropic's [devcontainer egress guidance](https://code.claude.com/docs/en/devcontainer#restrict-network-egress) if tightening this later.

## Base image
`cgr.dev/chainguard/node:latest-dev`, not the default distroless `latest` tag. Chainguard's non-dev tags ship no shell and no package manager by design — correct for a production runtime, but it breaks the VS Code integrated terminal and Claude Code's Bash tool outright. The `-dev` variant keeps Chainguard's hardened, Wolfi-based, cosign-signed, SBOM'd base while adding `apk` and a shell. The usual Chainguard pattern of multi-stage-building down to the minimal tag doesn't apply here, since nothing built in this image ships to production — it only ever runs as an interactive dev environment.

A named, fixed non-root user (`claude`, uid 1000) is created explicitly in the Dockerfile rather than relying on whatever default user the base image ships. `--dangerously-skip-permissions` refuses to run as root either way, and an explicit user is easier to reason about than an inherited one.

## Claude Code install
Installed from the Dockerfile (`npm install -g @anthropic-ai/claude-code@<version>`) rather than the [Claude Code Dev Container Feature](https://github.com/anthropics/devcontainer-features/tree/main/src/claude-code), so the version is pinned and rebuilds are reproducible instead of always tracking latest. Default `latest`; pin with the bootstrap script's `--claude-version` flag for reproducible builds.

## Rancher Desktop compatibility
Confirmed compatible (unlike the `sbx` case, this is a known-good pattern rather than something tested end-to-end for this framework specifically): Rancher Desktop exposes a Docker-compatible CLI via the `dockerd (moby)` runtime setting, and VS Code's Dev Containers extension only needs a working `docker` CLI/daemon — it doesn't care which one. Select `dockerd (moby)` in Rancher Desktop's runtime settings if devcontainers don't build.

## Scripts and templates
Generated as a downloadable toolkit (artifact), not duplicated as text in this vault — same handling as the earlier `secure-dev-template` scaffold (2026-07-29 decision log), not the same handling as the short `claude-sandbox.sh`/`.ps1` launchers that do have reference copies under `scripts/` in this project folder. The toolkit contains `devcontainer.json`, `Dockerfile`, `postCreate.sh`, an empty `.mcp.json` template, and `bootstrap-claude-devcontainer.sh` / `.ps1` to scaffold them into a repo. Full setup walkthrough: [[Getting Started - Devcontainer Sandbox]].

## Status
Bootstrap script tested end to end: new repo, existing repo with no devcontainer, existing repo with a *different* existing devcontainer (confirms the named-alternate-config path), idempotent re-run with and without `--force`, `--dry-run`, `--mcp-config`. The Dockerfile itself was not build-tested — no Docker/network access in the environment that generated it. Smoke-test it before first real use, and diff the `apk add` package list against Chainguard's current node image docs if the build breaks (Chainguard rebuilds daily; package availability can shift). The PowerShell bootstrap script mirrors the bash one's logic but wasn't run through a PowerShell interpreter — same caveat as the existing `claude-sandbox.ps1`.
