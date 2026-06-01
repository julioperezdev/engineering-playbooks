---
name: backend-architecture-springboot
description: >
  Design, implement, or migrate Java/Spring Boot backend code using pragmatic
  domain-first architecture. Use this when creating bounded contexts, organizing
  application/domain/infrastructure layers, adding HTTP controllers, persistence
  adapters, external provider integrations, or migrating an existing backend
  toward clearer architectural boundaries.
license: Proprietary
---

# Backend Architecture With Spring Boot

Project-agnostic guide for Spring Boot backends organized by domain and bounded
context. The goal is clean internal boundaries without unnecessary ceremony,
decorative interfaces, or long class names that do not improve the design.

---

## Principles

- Organize first by domain or bounded context, then by technical responsibility.
- Inside each context, use `application`, `domain`, and `infrastructure`.
- Keep names simple, explicit, and close to the language of the product.
- Avoid redundant suffixes such as `UseCase`, `Port`, `Impl`, or `Adapter`
  unless they clarify a real boundary.
- Create interfaces only when there is an external boundary, more than one
  reasonable implementation, or a concrete testing/design benefit.
- Introduce Value Objects when they protect real invariants or reduce ambiguity,
  not as a default ceremony.
- Migrate existing code gradually when touching a feature.
- Avoid broad refactors when the requested change does not need them.

---

## Target Structure

```text
src/main/java/<base-package>/
├── shared/
│   ├── config/
│   ├── error/
│   ├── security/
│   └── util/
└── <bounded-context>/
    ├── application/
    ├── domain/
    └── infrastructure/
        ├── http/
        ├── messaging/
        │   └── <provider>/
        ├── jobs/
        ├── repository/
        │   └── <data-source>/
        ├── ai/
        │   └── <provider>/
        ├── email/
        │   └── <provider>/
        ├── payments/
        │   └── <provider>/
        └── <adapter-kind>/
            └── <provider-or-source>/
```

Example bounded contexts:

- `identity`: registration, login, sessions, users, permissions.
- `catalog`: products, categories, pricing metadata.
- `orders`: carts, checkout, order lifecycle.
- `billing`: plans, subscriptions, invoices, payment providers.
- `notifications`: email, push notifications, outbound events.
- `usage`: quotas, limits, metering, consumption.
- `content`: documents, sections, publishing workflows.

Not every context must exist on day one. Create a context when there is real code
to place there.

---

## Layer Responsibilities

### `application`

Orchestrates use cases for the context.

Can:

- coordinate domain models, repositories, and external services;
- manage transactions;
- validate application-level rules;
- return response DTOs or simple application results.

Must not:

- depend on HTTP details;
- build long prompts or provider payloads inline;
- know concrete APIs for databases, queues, payment providers, email providers,
  LLM providers, or file storage;
- serialize final transport responses.

Preferred names:

- `CustomerService`
- `OrderService`
- `UsageService`

Avoid ceremonial names when they do not add clarity:

- `CreateCustomerUseCase`
- `OrderInteractor`
- `CustomerApplicationService`

Method conventions:

- Use simple verbs that match use cases.
- Use `create(...)` for creating system resources.
- Use `find...(...)` for optional reads. Return `Optional<T>` for one result and
  `List<T>` or `Page<T>` for many results. Do not throw for missing data.
- Use `get...(...)` for mandatory reads. Return `T` and throw an application
  exception when the resource does not exist.
- Use `update(...)` for modifications.
- Use `delete(...)` for removals.
- Use more specific domain verbs only when `create` or `update` hides important
  intent.
- In HTTP controllers, endpoint-oriented names such as `join`, `checkout`, or
  `publish` are acceptable when they delegate to application methods.
- In repositories, use `findBy...(...)` for optional searches and `save(model)`
  for create/update persistence.

### `domain`

Contains the central language and rules of the context.

Can include:

- domain models without infrastructure dependencies;
- enums;
- domain rules;
- internal contracts when there is a real boundary.

Domain models must not depend on JPA, PostgreSQL, MySQL, queues, HTTP, file
systems, cloud SDKs, or third-party provider APIs.

### `infrastructure`

Contains concrete adapters by channel, provider, or data source.

Do not require generic `input` and `output` folders. Adapter direction should be
clear from class names:

- `Controller`: incoming HTTP.
- `Consumer`: incoming messaging.
- `Job`: scheduled or batch entry point.
- `Publisher`: outgoing messaging.
- `Client`: outgoing external API.
- `Repository`: persistence or read/write adapter.

Example:

```text
orders/
└── infrastructure/
    ├── http/
    │   └── OrderController.java
    ├── messaging/
    │   └── kafka/
    │       ├── OrderPaidConsumer.java
    │       └── OrderEventPublisher.java
    ├── jobs/
    │   └── OrderExpirationJob.java
    ├── payments/
    │   └── stripe/
    │       └── StripePaymentClient.java
    └── repository/
        └── postgres/
            ├── OrderJpaRepository.java
            ├── OrderBaseJpaRepository.java
            └── OrderJpaEntity.java
```

---

## HTTP Adapters

`infrastructure.http` contains incoming HTTP adapters:

- controllers;
- request/response DTOs specific to the API;
- mapping between HTTP DTOs and application calls.

Controllers should stay thin. They should not contain business rules, long
provider payloads, complex queries, or direct calls to external providers.

---

## Repository Adapters

`infrastructure.repository` contains persistence or read/write adapters grouped
by concrete source:

```text
<bounded-context>/
└── infrastructure/
    └── repository/
        ├── postgres/
        ├── mysql/
        ├── mongo/
        ├── s3/
        └── external-api/
```

For Spring Data JPA, this pattern is recommended:

```text
repository/postgres/
├── XJpaRepository.java
├── XBaseJpaRepository.java
└── XJpaEntity.java
```

Responsibilities:

- `XJpaEntity`: JPA mapping for the table.
- `XBaseJpaRepository`: Spring Data interface extending `JpaRepository`.
- `XJpaRepository`: adapter used by `application`; receives and returns domain
  models and owns private `toEntity` and `toModel` mapping.

Example domain repository contract:

```java
public interface CustomerRepository {
    Customer save(Customer customer);
    boolean existsByEmail(String email);
    Optional<Customer> findByEmail(String email);
    Optional<Customer> findById(UUID id);
}
```

Example JPA adapter:

```java
@Repository
@RequiredArgsConstructor
class CustomerJpaRepository implements CustomerRepository {
    private final CustomerBaseJpaRepository jpa;

    public Customer save(Customer customer) {
        return toModel(jpa.save(toEntity(customer)));
    }

    private CustomerJpaEntity toEntity(Customer model) {
        // map fields
    }

    private Customer toModel(CustomerJpaEntity entity) {
        // map fields
    }
}
```

Domain models should not contain JPA annotations.

---

## External Providers

External integrations live in `infrastructure` under a folder that describes the
provider category and concrete provider.

Examples:

```text
notifications/infrastructure/email/sendgrid/SendgridEmailSender.java
billing/infrastructure/payments/stripe/StripePaymentClient.java
content/infrastructure/ai/openai/OpenAiContentGenerator.java
orders/infrastructure/messaging/kafka/OrderEventPublisher.java
```

For LLM integrations, separate:

- prompt or request construction;
- model invocation;
- response parsing and validation;
- cost estimation or guardrails when relevant.

Do not mix prompt building, provider SDK calls, and parsing in one large method.

---

## Shared Code

`shared` is for code that is truly cross-cutting.

Can include:

- Spring configuration;
- security;
- global error handling;
- small utilities;
- base clients reused by multiple contexts.

Do not use `shared` as a drawer for code that lacks an obvious context.

---

## Interfaces

Use interfaces when there is a clear boundary or a practical reason.

Good candidates:

- domain repository contracts;
- payment clients;
- email senders;
- object storage exporters;
- LLM/content generators;
- clocks when tests need deterministic time;
- message publishers or consumers at context boundaries.

Avoid interfaces when there is only one obvious implementation and no meaningful
testing or design benefit.

Prefer simple names:

```java
interface ContentGenerator { ... }
class OpenAiContentGenerator implements ContentGenerator { ... }
```

Avoid:

```java
interface ContentGeneratorPort { ... }
class ContentGeneratorAdapterImpl implements ContentGeneratorPort { ... }
```

---

## DTOs And Mappers

- HTTP DTOs live close to the controller in `infrastructure.http`.
- Internal DTOs live in `application` only when needed.
- Do not create mappers for trivial assignments.
- Create a mapper when it avoids duplication, protects a boundary, or improves
  clarity.
- In repository adapters with separate persistence entities, keep `toEntity` and
  `toModel` private while the mapping remains simple.

---

## Errors

Keep the HTTP error contract defined by the project. A common shape is:

```json
{
  "code": "CUSTOMER_NOT_FOUND",
  "message": "Customer was not found",
  "timestamp": "2026-01-01T12:00:00Z",
  "requestId": "..."
}
```

Application exceptions should expose stable business codes, for example:

- `CUSTOMER_NOT_FOUND`
- `ORDER_NOT_PAYABLE`
- `GENERATION_FAILED`
- `QUOTA_EXCEEDED`

Do not leak raw provider errors or internal stack traces to clients.

---

## Tests

For each backend change, choose the minimum test level that covers the risk.

Recommended tests:

- application services with mocks for external boundaries;
- HTTP controllers with `MockMvc` for contracts and validation;
- prompt/request builders with focused assertions;
- response parsers with valid and invalid payloads;
- repositories with integration tests when custom queries or mappings matter;
- external providers with opt-in smoke tests, never mandatory in local unit
  test runs.

Provider calls must not run in `mvn test` by default.

For real provider tests:

- use explicit variables such as `RUN_PROVIDER_IT=true`;
- document cost and impact;
- fail fast when credentials are missing;
- keep test payloads small.

---

## Gradual Migration

Existing backends can migrate in slices.

Rules:

1. Move an existing feature into the target context when the feature is already
   being changed.
2. Preserve public endpoints and contracts unless the work explicitly changes
   them.
3. Move tests together with code.
4. Avoid mixing architectural migration with large business changes.
5. Do not rename classes only for purity when names are already clear.
6. Do not modify already-applied database migrations unless the project has a
   controlled process for doing so.

Suggested order:

1. Start with an isolated context that has few dependencies.
2. Move a read-heavy context before a write-heavy or provider-heavy context.
3. Migrate contexts with external providers after core boundaries are proven.
4. Leave security, billing, and shared cross-cutting code until the direction is
   stable, unless they are the current source of pain.

---

## Checklist

- [ ] New code is inside the correct bounded context.
- [ ] Controller is thin.
- [ ] Main orchestration lives in `application`.
- [ ] External integration lives in the correct `infrastructure` adapter.
- [ ] Domain models do not depend on JPA or provider APIs.
- [ ] Names are short and non-redundant.
- [ ] Interfaces represent real boundaries or practical testing needs.
- [ ] Value Objects are introduced only when they protect meaningful invariants.
- [ ] Tests cover the risk of the change.
- [ ] `mvn test` or `mvn verify` was run when applicable.

---

## Resources

- `examples/package-structure.md`
- `examples/jpa-repository-adapter.md`
- `checklists/backend-change-checklist.md`
- `checklists/migration-checklist.md`
