---
tags: [secure-dev-framework, index]
status: in-progress
---

# Secure Dev Framework

A reusable skeleton for secure development with Claude Code. Built to be usable for solo side projects now, with an eye toward understanding what changes for multi-team monorepos later.

## Structure
- [[01 - Threat Model and Scope]] — what we're defending against, and what we're explicitly not
- [[02 - Claude Code Control Surface]] — permissions, sandboxing, hooks, MCP policy
- [[03 - Supply Chain and Secrets]] — dependency management, secret handling, SBOM
- [[04 - CICD Gates]] — pre-commit / PR blocking vs. warning policy, DAST scope
- [[05 - Tool Selections (JS-TS)]] — concrete tool choices for the JS/TS stack
- [[06 - Governance and Decision Log]] — running log of decisions and open questions
- [[07 - Devcontainer Sandbox (Chainguard)]] — second sandbox profile: Chainguard-based devcontainer, restricted-disk, no secrets
- [[Getting Started - Devcontainer Sandbox]] — setup, accounts, and script walkthrough for the devcontainer sandbox

## Status
Actively being defined via conversation with Claude. Each page below reflects the current state of decisions — check the decision log for what's still open.
