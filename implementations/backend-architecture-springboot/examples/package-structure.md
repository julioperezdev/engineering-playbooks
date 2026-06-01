# Package Structure Example

Use this as a starting point and replace contexts, providers, and package names
with project-specific names.

```text
src/main/java/com/example/app/
├── shared/
│   ├── config/
│   ├── error/
│   ├── security/
│   └── util/
├── identity/
│   ├── application/
│   │   └── IdentityService.java
│   ├── domain/
│   │   ├── User.java
│   │   └── UserRepository.java
│   └── infrastructure/
│       ├── http/
│       │   ├── AuthController.java
│       │   ├── LoginRequest.java
│       │   └── LoginResponse.java
│       └── repository/
│           └── postgres/
│               ├── UserJpaRepository.java
│               ├── UserBaseJpaRepository.java
│               └── UserJpaEntity.java
└── orders/
    ├── application/
    │   └── OrderService.java
    ├── domain/
    │   ├── Order.java
    │   ├── OrderRepository.java
    │   └── PaymentClient.java
    └── infrastructure/
        ├── http/
        │   ├── OrderController.java
        │   ├── CreateOrderRequest.java
        │   └── OrderResponse.java
        ├── payments/
        │   └── stripe/
        │       └── StripePaymentClient.java
        └── repository/
            └── postgres/
                ├── OrderJpaRepository.java
                ├── OrderBaseJpaRepository.java
                └── OrderJpaEntity.java
```

Notes:

- `identity` and `orders` are contexts, not technical layers.
- HTTP DTOs stay near controllers.
- Provider-specific classes stay under `infrastructure`.
- Domain contracts use simple names such as `PaymentClient`.
