---
name: spring-dto-validator
description: Generate Spring Boot request DTOs, validation annotations, controller method signatures, and validation error handling. Use this when creating or updating request models for APIs.
license: Proprietary
---

# Purpose
Create consistent request DTOs and Bean Validation rules for controllers.

# When to use
- New POST/PUT/PATCH endpoint
- Request model refactor
- Add validation constraints
- Add validation error handling

# Rules
- Controllers receive DTOs, not entities.
- Use Bean Validation annotations when constraints are known.
- Keep validation messages consistent.
- Use `@Valid` at controller boundary.
- Prefer global exception handling for validation failures.

# Deliverables
- request DTO
- controller signature
- sample validation annotations
- exception handler snippet