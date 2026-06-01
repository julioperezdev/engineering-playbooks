# Conventional Commits With Issue References

These examples are intentionally project-agnostic. Replace issue IDs, scopes,
and branch prefixes with the convention used by the target repository.

## Feature Work

```bash
git commit -m "feat(api): add customer search endpoint CRM-25"
git commit -m "test(api): add customer search integration tests CRM-25"
git commit -m "docs(api): document customer search filters CRM-25"
git commit -m "feat(api): complete customer search flow - Closes CRM-25"
```

## Bug Fix

```bash
git commit -m "fix(auth): reject expired reset tokens SEC-14"
git commit -m "test(auth): cover expired reset token rejection SEC-14"
git commit -m "fix(auth): complete reset token expiry handling - Fixes SEC-14"
```

## Refactor

```bash
git commit -m "refactor(db): move query mapping into repository DATA-8"
git commit -m "test(db): preserve query mapping behavior DATA-8"
```

## Breaking Change

```text
feat(api): rename customerId to accountId API-141

BREAKING CHANGE: response payloads now expose accountId instead of customerId.
Clients must update field mapping before deploying this version.
```

## Multi-Line Commit With Context

```text
fix(billing): make invoice webhook processing idempotent BILL-88

Store processed webhook IDs before applying invoice state changes.
This prevents duplicate provider deliveries from charging usage twice.

Fixes BILL-88
```

## Pull Request Closes The Issue

```bash
git commit -m "feat(search): add saved search model SEARCH-31"
git commit -m "feat(search): expose saved search endpoints SEARCH-31"
git commit -m "test(search): cover saved search lifecycle SEARCH-31"
```

PR body:

```text
Closes SEARCH-31
```
