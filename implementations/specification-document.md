---
name: specification-document
description: Create or review software specification documents. Use this when asked to draft, refine, critique, or complete a spec, SDD, technical specification, plan, or implementation tasks.
license: Proprietary
---

# Purpose
Turn vague ideas or partial requirements into implementation-ready specification artifacts.

# When to use
- User asks for a specification document.
- User provides a draft spec and wants review.
- User wants `spec.md`, `plan.md`, `tasks.md`.
- User wants ambiguity detection before coding.

# Inputs expected
- Problem statement
- Context/business goal
- Known constraints
- Existing architecture if available

# Outputs expected
- `spec.md`
- `plan.md`
- `tasks.md`
- Open questions section if needed

# Process
1. Identify problem, goal, scope, out-of-scope.
2. Extract functional requirements.
3. Extract non-functional requirements.
4. Separate WHAT/WHY from HOW.
5. Create acceptance criteria.
6. List open questions explicitly.
7. Produce implementation plan and task breakdown.

# Rules
- Do not silently assume critical requirements.
- Prefer testable acceptance criteria.
- Call out ambiguity explicitly.
- Keep the main document readable.
- Put heavy detail in supporting templates or appendices.

# Checklist
- [ ] Scope defined
- [ ] Out-of-scope defined
- [ ] Functional requirements listed
- [ ] Non-functional requirements listed
- [ ] Acceptance criteria are testable
- [ ] Open questions captured
- [ ] Risks/trade-offs captured

# Resources
- `templates/spec.template.md`
- `templates/plan.template.md`
- `templates/tasks.template.md`
- `checklists/spec-review-checklist.md`

# Response format
Return the result in clearly separated sections and keep naming stable.