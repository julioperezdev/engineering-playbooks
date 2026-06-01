# Backend Migration Checklist

- [ ] The migrated slice is already being touched by the current work.
- [ ] Public endpoint behavior is preserved unless intentionally changed.
- [ ] Tests move together with migrated code.
- [ ] Migration does not include unrelated business changes.
- [ ] Class/package renames improve boundaries or readability.
- [ ] Already-applied database migrations remain untouched.
- [ ] Old package references are removed.
- [ ] Dependency direction still points inward toward the domain/application code.
- [ ] Pull request description explains migration scope and risk.
