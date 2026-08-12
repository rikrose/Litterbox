---
tags: [secure-dev-framework]
---

# Claude Code Control Surface

## Core model
Because we've decided not to care about destructive-but-contained actions, **the sandbox boundary is the real security boundary** — not Claude Code's own permission-prompt system. Permissions reduce friction and catch obvious mistakes; they are not what we're relying on to stop credential leakage or unintended external actions.

## Sandboxing
- Needs to be a container/VM with **no host filesystem access**.
- **Network egress limited to an allowlist** (package registries, chosen git remotes). This is the actual control against credential exfiltration and unintended external actions — not the permissions layer.
- Container tech: **Docker Sandboxes**, launched via the standalone **`sbx` CLI** (microVM, private Docker daemon per sandbox) — see [[05 - Tool Selections (JS-TS)]].
- **`sbx` supersedes the old Docker-Desktop-integrated `docker sandbox` command**, which Docker deprecated mid-2026. `sbx` doesn't require Docker Desktop — each sandbox is its own microVM on native virtualization (Hyper-V / virtualization.framework / KVM) with its own embedded Docker daemon, independent of whatever container runtime is installed for everyday work. That means it runs fine alongside **Rancher Desktop** (or any other runtime) with no conflict — Rancher Desktop stays the day-to-day container engine; `sbx` is a separate layer used only for agent sandboxing.
- Linux is now properly supported via `sbx` + KVM, not just covered by the fallback Dockerfile. See decision log 2026-08-02.

**Second profile added 2026-08-11:** a devcontainer-based sandbox for cases where a devcontainer specifically is the right tool (editor-integrated, team-shareable via git). Different trade-offs than the profile above, not a replacement for it — disk scope is one configurable subdirectory rather than full microVM isolation, and network egress is left open rather than allowlisted. See [[07 - Devcontainer Sandbox (Chainguard)]].

## Secrets / .env
- **No `.env` files at all.** Secrets are injected as environment variables into the sandbox at process start, sourced from Infisical, never persisted to disk. This removes the "does Claude have file access to secrets" question entirely — there's no file to access.
- The devcontainer profile sidesteps this differently: it never installs or invokes Infisical at all, rather than injecting from it. See [[07 - Devcontainer Sandbox (Chainguard)]].

## Hooks
- Used for **observability/audit logging**, not blocking. We don't need Claude to ask permission for contained actions, but we do want a record of what it did — e.g. in case a supply-chain compromise happened *through* Claude (such as pulling a malicious package).

## MCP servers
- Allowlist required even inside the sandbox. Sandboxing Bash execution does not sandbox tool calls Claude makes directly to MCP servers — a malicious/compromised MCP server is its own supply-chain vector.
- **Allowlisted: Obsidian MCP connection** — already active, used for this documentation itself.
- No other MCP servers evaluated yet.
- The devcontainer profile has its own, separately-configurable allowlist per project — see [[07 - Devcontainer Sandbox (Chainguard)]].

## Claude Code in CI
- **Claude does not run in CI.** The point of the CI checks is to not have to trust Claude — so Claude is not involved in checking its own work. See [[04 - CICD Gates]].
