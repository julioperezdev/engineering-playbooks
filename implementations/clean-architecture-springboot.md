---
name: clean-architecture-springboot
description: Generate or refactor backend code in Java/Spring Boot following the repository's Clean Architecture style. Use this when creating new features, layers, packages, or refactoring flows.
license: Proprietary
---

# Purpose
Implement backend features with clear separation between domain, application/use cases, infrastructure, and entry points.

# When to use
- New endpoint
- New use case
- Refactor service layer
- Create repository port and adapter
- Create package/module structure

# Rules
- Domain must not depend on infrastructure.
- Controllers are thin and orchestration-heavy logic belongs outside controllers.
- Request/response DTOs are mandatory for controller boundaries.
- Persistence concerns stay in adapters/repositories.
- Prefer explicit use case names.

# Expected artifacts
- package structure
- DTOs
- controller
- use case/service
- port interfaces
- adapter implementations
- mapper guidance