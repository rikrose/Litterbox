---
tags: [secure-dev-framework]
---

# Threat Model and Scope

## In scope (what we're defending against)
- **Supply-chain compromise** — malicious/compromised dependencies, MCP servers, or tooling.
- **Credential leakage** — secrets ending up in files, commits, logs, or exfiltrated over the network.
- **Claude taking unintended actions** — not just destructive ones. Includes actions taken under prompt injection from content Claude reads (files, web pages, tool output).

## Explicitly out of scope
- **Destructive actions by Claude within its own sandbox.** We don't care if Claude deletes/breaks things inside the sandbox, because the sandbox is disposable and has no access outside itself. This significantly simplifies the permissions layer — see [[02 - Claude Code Control Surface]].

## Compliance
- No compliance targets at this time (no SOC 2 / FedRAMP / etc.).
- SBOM generation is a "nice to have," not a requirement — see [[05 - Tool Selections (JS-TS)]].

## Intended usage context
- Primary use case: solo side projects.
- Secondary goal: use this as a way to learn what changes when scaling the same approach to a multi-team monorepo (shared tooling, managed/enforced settings, org-wide policy). Not being built for that today, but decisions should note where a solo-project shortcut wouldn't hold up at team scale.

## Stack
- Primary target: JavaScript/TypeScript.
- Project shape: mix of web apps/APIs and libraries/scripts/CLIs — not committing to one, so tooling should support both (see DAST scoping in [[04 - CICD Gates]]).
