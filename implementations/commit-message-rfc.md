---
name: commit-message-rfc
description: Generate commit messages aligned with repository conventions, including RFC, ticket, or issue references when provided. Use this when preparing commits for feature, bugfix, refactor, or release work.
license: Proprietary
---

# Purpose
Create clear, traceable commit messages with references to RFCs or tickets.

# When to use
- Before committing changes
- When rewriting a poor commit message
- When grouping work under an RFC

# Rules
- Prefer imperative mood.
- Mention the main change first.
- Include RFC / ticket reference when available.
- Avoid vague messages like "fix stuff".
- Keep format consistent across the repo.

# Example output patterns
- feat: add terminal lookup by office id - RFC 24847
- fix: handle null permission mapping in user finder - RFC 25095
- refactor: move validation flow to request DTO - RFC 24850