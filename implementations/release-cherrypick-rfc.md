---
name: release-cherrypick-rfc
description: Prepare release promotion packages between environments using cherry-picks and RFC context. Use this when moving changes from feature to dev, dev to test, or test to prod.
license: Proprietary
---

# Purpose
Standardize release packages and cherry-pick plans between environments.

# When to use
- feature -> dev
- dev -> test
- test -> prod
- RFC-based selective promotion
- release note preparation

# Inputs expected
- source branch/environment
- target branch/environment
- commit hashes
- RFC / ticket reference
- reason for promotion
- risk summary

# Output expected
- promotion summary
- ordered cherry-pick commands
- affected modules
- validation checklist
- rollback note

# Rules
- List commits explicitly in intended order.
- Separate mandatory from optional picks.
- Include RFC/ticket linkage.
- Mention dependencies or blockers.
- Mention validation steps after promotion.

# Suggested output sections
1. Objective
2. Source / target
3. Commits to promote
4. Cherry-pick commands
5. Risks
6. Validation checklist
7. Rollback note