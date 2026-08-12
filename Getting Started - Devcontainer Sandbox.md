---
tags: [secure-dev-framework, howto]
---

# Getting Started — Devcontainer Sandbox

One-time setup plus the exact commands to add the Chainguard devcontainer sandbox to a repo. Design rationale lives in [[07 - Devcontainer Sandbox (Chainguard)]]; this page is just the checklist.

## Required software
- **Docker Desktop, or Rancher Desktop set to the `dockerd (moby)` runtime** — either works; VS Code's Dev Containers extension only needs a working `docker` CLI/daemon. See the Rancher Desktop note in [[07 - Devcontainer Sandbox (Chainguard)]].
- **VS Code + the Dev Containers extension** (`ms-vscode-remote.remote-containers`) — or another Dev Containers–spec editor (GitHub Codespaces, JetBrains + Gateway, Cursor).
- **git**
- The bootstrap toolkit itself (delivered as an artifact — see [[07 - Devcontainer Sandbox (Chainguard)]] for why it isn't duplicated as text here).

## Accounts needed
| Account | Why |
|---|---|
| Anthropic / Claude | Sign in to Claude Code inside the container (`claude` → browser OAuth). A Claude subscription or a Console API key both work. |
| None, for Chainguard | `cgr.dev/chainguard/node` is a public Starter image, pullable anonymously — no login needed. Chainguard's free tier is rate-limited and can lag their commercial tier slightly; fine for solo use, worth knowing if pulls start failing under heavy use. |
| GitHub (or wherever the repo lives) | Only relevant for pushing/hosting the repo — the bootstrap script itself never touches git remotes. |
| Whatever each allowlisted MCP server needs | Unchanged by this sandbox — set up server auth the normal way; this profile only controls *which* servers are allowed to be there. |
| ~~Infisical~~ | Not needed for this profile — that's the point. |

## Add it to a new repository
```bash
./devcontainer-sandbox-toolkit/scripts/bootstrap-claude-devcontainer.sh new ~/code/my-new-app
```
Creates `~/code/my-new-app`, `git init`s it, and scaffolds `.devcontainer/` plus a `claude-workspace/` directory.

## Add it to an existing repository
```bash
cd ~/code/my-existing-app
~/downloads/devcontainer-sandbox-toolkit/scripts/bootstrap-claude-devcontainer.sh add
```
- No `.devcontainer/` yet → this creates one.
- Already has a `.devcontainer/devcontainer.json` (someone else's config) → this adds the sandbox as a **named alternate configuration** at `.devcontainer/claude-sandbox/` instead of overwriting it. VS Code's "Reopen in Container" shows a picker when there's more than one configuration.
- Already has *this* sandbox's config from an earlier run → updates it in place.
- Move or symlink whatever Claude needs to work on into the printed workspace subdirectory (default `claude-workspace/`) — that's the only part of the repo visible inside the container.

Windows without WSL2/Git Bash: use `bootstrap-claude-devcontainer.ps1` with the equivalent `-WorkspaceSubdir`, `-McpConfig`, etc. flags — see the caveat about it in [[07 - Devcontainer Sandbox (Chainguard)]] before relying on it.

## Common flags
| Flag | Purpose |
|---|---|
| `--workspace-subdir <dir>` | Which subdirectory gets mounted as `/workspace` (default `claude-workspace`) — e.g. `--workspace-subdir packages/api` for a monorepo package. |
| `--mcp-config <file>` | Seed `.mcp.json` from a ready-made allowlist instead of starting empty. |
| `--claude-version <ver>` | Pin the Claude Code CLI version instead of tracking latest. |
| `--node-image-tag <tag>` | Pin a Chainguard node image tag, e.g. `22-dev`, instead of `latest-dev`. |
| `--dry-run` | See what would be written without writing it. |
| `--force` | Overwrite files that already exist instead of refusing. |

Run with `--help` for the full list.

## First run
1. Open the repo in VS Code.
2. Command Palette → **Dev Containers: Reopen in Container** (pick "claude-sandbox" if prompted to choose a configuration).
3. First build pulls `cgr.dev/chainguard/node:latest-dev` and installs Claude Code — a few minutes the first time, cached after.
4. In the integrated terminal: `claude`, then sign in through the browser flow.
5. Approve the project's MCP servers when prompted (only relevant if `.mcp.json` isn't empty).
6. Start working. Claude can only see `claude-workspace/` (or whichever `--workspace-subdir` was chosen), has no secrets, and can reach the open web.

## Adding MCP servers later
From the container terminal:
```bash
claude mcp add --transport http <name> <url> --scope project
```
Writes to `.mcp.json` at the workspace root using Claude Code's own tooling — commit it, project-scoped MCP config is meant to be checked in.

## If you want git access
By default `.git` isn't mounted, so git commands don't work inside this sandbox — see the "Disk restriction" section of [[07 - Devcontainer Sandbox (Chainguard)]] for why. To change that, uncomment the `.git` bind mount in `.devcontainer/devcontainer.json`'s `mounts` array. This gives Claude read/write access to the whole repository's history, not just the restricted subdirectory — do it deliberately, per-project, not as a blanket default.

## Verifying the sandbox
`postCreateCommand` runs a checklist automatically on container creation: confirms `.git` isn't visible (unless opted in above), scans for common secret env vars and `.env`-style files, and lists the MCP servers `.mcp.json` will ask you to approve. Re-run it manually any time with `bash .devcontainer/postCreate.sh`.

## Known gaps
- The Dockerfile wasn't build-tested when this toolkit was generated (no Docker/network access at the time) — smoke-test the first build.
- The PowerShell bootstrap script mirrors the bash one's logic but wasn't run through a PowerShell interpreter — validate with `-DryRun` before relying on it.
- Network egress is intentionally open, not allowlisted — see "Network" in [[07 - Devcontainer Sandbox (Chainguard)]] if tightening it later.
