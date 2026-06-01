# Commit Grouping Plan Example

Use a grouping plan when the working tree contains multiple logical changes.
Messages should be ordered so each commit leaves the repository in a coherent
state.

## Input Summary

```text
- Added customer search endpoint.
- Added request validation for search filters.
- Added integration tests.
- Updated API documentation.
- Reformatted unrelated billing files.
```

## Recommended Plan

```text
1. feat(api): add customer search endpoint CRM-25
2. test(api): cover customer search filters CRM-25
3. docs(api): document customer search parameters CRM-25
4. style(billing): format billing service files
```

## Notes

- The unrelated formatting is separated from the feature work.
- The issue is linked in feature/test/docs commits.
- No commit closes the issue because many teams prefer closing from the PR body.

## PR Closing Line

```text
Closes CRM-25
```
