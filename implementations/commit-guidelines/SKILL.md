---
name: commit-guidelines
description: >
  Create, review, and standardize commit messages and branch names using
  Conventional Commits with optional issue tracker references. Use this when
  preparing commits, naming branches, linking commits to tickets, closing issues
  from commits, reviewing commit history, or configuring commit message checks.
license: Proprietary
---

# Commit Guidelines

Project-agnostic convention for Git commits, branch names, and issue tracker
references. Based on [Conventional Commits v1.0](https://www.conventionalcommits.org).

This guide works with Linear, Jira, GitHub Issues, Azure Boards, or any tracker
that uses stable issue IDs.

---

## When To Use

- Creating a commit message for staged or unstaged changes.
- Splitting a working tree into logical commits.
- Reviewing an existing commit message or commit history.
- Naming a branch for issue-based work.
- Linking commits or pull requests to issue tracker IDs.
- Deciding whether a commit or PR should close an issue.
- Configuring optional commit message enforcement.

---

## Inputs Expected

- Summary of the change or a diff/git status.
- Issue ID when traceability is required.
- Project scope list when one exists.
- Whether the issue should be linked only or closed.
- Any breaking-change, migration, or release-note context.

---

## Outputs Expected

- Recommended commit message.
- Optional commit body and footer.
- Commit grouping plan when changes should be split.
- Branch name suggestion when requested.
- Review findings for invalid or unclear commits.
- Optional commitlint setup guidance.

---

## Process

1. Inspect the changed files and identify the intent of the work.
2. Group changes by logical outcome, not by file type alone.
3. Choose the Conventional Commit type.
4. Choose the narrowest meaningful scope.
5. Add issue references when the project expects traceability.
6. Decide whether the issue should be linked or closed.
7. Add a body when the "why", risk, or migration path is not obvious.
8. Add a breaking-change marker or footer when compatibility changes.
9. Return the commit message or a commit plan with messages in order.

---

## Message Structure

```text
<type>(<scope>): <short imperative description> <ISSUE-ID>

<optional body>

<optional footer>
```

Examples:

```bash
git commit -m "feat(auth): add refresh token rotation AUTH-42"
git commit -m "fix(api): handle missing pagination params API-118"
git commit -m "docs(readme): document local setup DOCS-7"
```

For complex changes, prefer a multi-line message:

```text
feat(auth): add refresh token rotation AUTH-42

Rotate refresh tokens after every successful refresh request.
Store token family metadata so reuse can be detected and revoked.

Closes AUTH-42
```

Use the issue ID format from the project, for example `AUTH-42`, `PROJ-123`,
`GH-52`, `#52`, or `ENG-202`.

---

## Basic Rules

- Use imperative mood: "add endpoint", not "added endpoint".
- Keep the first line short enough to scan in terminals and GitHub.
- Use lowercase for type, scope, and description.
- Do not end the short description with a period.
- Keep one logical change per commit.
- Include an issue ID when the project requires traceability.
- Prefer the body for context, trade-offs, or migration notes.

---

## Types

| Type | Use when | Semver impact |
|---|---|---|
| `feat` | Adds user-visible functionality | minor |
| `fix` | Fixes a bug | patch |
| `perf` | Improves performance | patch |
| `refactor` | Changes code structure without changing behavior | none |
| `style` | Formatting or whitespace changes only | none |
| `test` | Adds or updates tests | none |
| `docs` | Updates documentation only | none |
| `chore` | Performs maintenance, tooling, or dependency work | none |
| `ci` | Changes CI/CD configuration | none |
| `build` | Changes build system, packaging, or generated artifacts | none |
| `revert` | Reverts a previous commit | none |

---

## Scopes

Scopes should identify the bounded area affected by the change. Keep them short,
stable, and meaningful to the team.

Common scope examples:

| Scope | Covers |
|---|---|
| `api` | HTTP endpoints, controllers, route contracts |
| `auth` | Authentication, authorization, sessions, tokens |
| `db` | Schema, migrations, database access |
| `ui` | User interface components and pages |
| `config` | Application configuration and environment handling |
| `logging` | Logs, audit events, tracing, monitoring |
| `billing` | Payments, subscriptions, invoices |
| `email` | Email templates, delivery, notification flows |
| `ci` | Pipelines, checks, automation |
| `docs` | Documentation and examples |

Projects may define their own scope list in `docs/conventions/commit-scopes.md`
or an equivalent local file.

Scope selection rules:

- Prefer bounded contexts when the project has them: `orders`, `billing`,
  `identity`, `notifications`.
- Prefer feature/domain names for product changes: `checkout`, `search`,
  `reports`.
- Use technical scopes for truly cross-cutting work: `ci`, `config`, `docs`,
  `build`, `deps`.
- Avoid scopes that are too broad to be useful, such as `app`, `backend`,
  `frontend`, `misc`, or `general`, unless the project explicitly uses them.
- Omit the scope only when the change is genuinely repo-wide or the project does
  not require scopes.

---

## Issue Tracker References

Use the project's tracker ID at the end of the short description when linking a
commit without closing the issue.

```bash
git commit -m "feat(api): add customer search endpoint CRM-25"
git commit -m "fix(auth): reject expired password reset tokens SEC-14"
git commit -m "test(db): cover migration rollback path DATA-8"
```

To close an issue from a commit or pull request, use the closing keyword expected
by the hosting platform or tracker.

```bash
git commit -m "feat(api): complete customer search flow - Closes CRM-25"
git commit -m "fix(auth): prevent refresh token reuse - Fixes SEC-14"
git commit -m "docs(setup): add onboarding guide - Resolves DOCS-7"
```

Common closing keywords include `Closes`, `Fixes`, and `Resolves`. Confirm the
exact behavior in the project's Git hosting and tracker integration.

Multiple issues can be referenced when the change genuinely touches them:

```bash
git commit -m "refactor(config): centralize environment loading OPS-11 API-19"
```

---

## Branch Names

Use the branch name generated by the issue tracker when available. Otherwise use
a predictable format:

```text
<owner-or-team>/<issue-id>-short-kebab-description
```

Examples:

```bash
git checkout -b platform/api-118-add-pagination-defaults
git checkout -b frontend/ui-52-improve-empty-state
git checkout -b security/sec-14-expire-reset-token
```

If the project uses another branch convention, follow the project convention and
keep issue IDs visible when traceability matters.

---

## Complete Issue Flow

```bash
# 1. Create branch
git checkout -b platform/api-118-add-pagination-defaults

# 2. Commit focused changes during development
git commit -m "feat(api): add default pagination params API-118"
git commit -m "test(api): cover pagination defaults API-118"
git commit -m "docs(api): document pagination behavior API-118"

# 3. Final commit or PR description closes the issue
git commit -m "feat(api): complete pagination default handling - Closes API-118"

# 4. Push and open pull request
git push origin platform/api-118-add-pagination-defaults
```

Many teams prefer closing issues from the pull request description instead of the
last commit. Either approach is valid if the project chooses one convention and
applies it consistently.

---

## Commit Grouping

When a working tree contains multiple intentions, return a commit plan instead
of one broad message.

Good grouping boundaries:

- production behavior change;
- tests that cover that behavior;
- documentation for that behavior;
- mechanical refactor with no behavior change;
- dependency or configuration update;
- generated files, formatting, or lockfile updates.

Avoid mixing:

- feature work and unrelated formatting;
- architectural migration and business behavior changes;
- dependency upgrades and code changes that are not required by the upgrade;
- multiple issue IDs when the work can be split cleanly;
- closing an issue in an intermediate commit.

Example plan:

```text
1. feat(api): add customer search endpoint CRM-25
2. test(api): cover customer search filters CRM-25
3. docs(api): document customer search parameters CRM-25
4. feat(api): complete customer search flow - Closes CRM-25
```

If the project closes issues from pull requests, do not add `Closes` to the final
commit. Put the closing keyword in the PR body instead.

---

## Breaking Changes

Use `!` after the type or scope when the change breaks compatibility:

```bash
git commit -m "feat(api)!: replace offset pagination with cursor pagination API-140"
```

Or use a footer when the reason or migration path needs more detail:

```text
feat(api): rename customerId to accountId API-141

BREAKING CHANGE: response payloads now expose accountId instead of customerId.
Clients must update field mapping before deploying this version.
```

Breaking changes include incompatible API changes, destructive database
migrations, removed configuration keys, renamed events, or changed auth behavior.

---

## Anti-Patterns

Avoid vague messages:

```bash
git commit -m "fixes"
git commit -m "wip"
git commit -m "changes"
```

Avoid overly broad commits:

```bash
git commit -m "feat: add auth and configure cors and create users table"
```

Prefer focused commits:

```bash
git commit -m "feat(auth): add login endpoint AUTH-12"
git commit -m "chore(config): configure cors origins AUTH-12"
git commit -m "chore(db): create users table AUTH-12"
```

Avoid missing type, scope, or tracker reference when the project requires them:

```bash
git commit -m "add login endpoint"
```

Prefer:

```bash
git commit -m "feat(auth): add login endpoint AUTH-12"
```

---

## Optional Enforcement

Use commitlint when the project wants automated validation.

Install:

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional husky
```

`commitlint.config.js`:

```js
module.exports = {
  extends: ["@commitlint/config-conventional"],
};
```

Hook:

```bash
npx husky init
echo 'npx --no -- commitlint --edit "$1"' > .husky/commit-msg
```

Projects that require issue IDs can extend commitlint with a custom rule or a
project-specific regular expression.

---

## Review Mode

When reviewing commits, lead with actionable findings:

- invalid type;
- missing or unclear scope;
- non-imperative description;
- overly broad commit;
- missing issue ID when required;
- incorrect closing keyword;
- missing breaking-change marker;
- body/footer needed for migration or risk context.

If a commit is valid, say so clearly and suggest no rewrite.

---

## Quick Reference

| Goal | Pattern |
|---|---|
| Link to issue | `type(scope): description ISSUE-123` |
| Close issue | `type(scope): description - Closes ISSUE-123` |
| Breaking change | `type(scope)!: description ISSUE-123` |
| Branch name | `<team>/<issue-id>-short-description` |
| Minimum format | `type(scope): description` |

---

## Resources

- `examples/conventional-commits-with-issues.md`
- `examples/commit-grouping-plan.md`
- `templates/commit-message.template.txt`
- `templates/branch-name.template.txt`
- `templates/commitlint.config.js`
- `checklists/commit-review-checklist.md`
- `checklists/pre-commit-checklist.md`
