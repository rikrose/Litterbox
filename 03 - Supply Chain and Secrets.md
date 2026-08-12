---
tags: [secure-dev-framework]
---

# Supply Chain and Secrets

## Secrets management
- Use a secrets manager/vault — not plaintext `.env` files (see [[02 - Claude Code Control Surface]]).
- TODO: pick the actual vault/secrets manager — see [[05 - Tool Selections (JS-TS)]].

## Secret scanning
- Pre-commit: blocking. Fast, high-confidence, cheap enough not to slow people down.
- CI/PR: blocking as well (defense in depth in case a pre-commit hook was bypassed).

## Dependency management
- TODO: lockfile policy, private vs. public registry, dependency vulnerability scanner.

## SBOM
- Bonus, not a requirement. Pick a tool that can generate one as a side effect of existing tooling if possible, rather than adding a dedicated step.
