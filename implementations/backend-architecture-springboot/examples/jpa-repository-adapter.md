# JPA Repository Adapter Example

This pattern keeps domain models free from JPA annotations while still using
Spring Data JPA for persistence.

```java
package com.example.app.customers.domain;

import java.util.Optional;
import java.util.UUID;

public interface CustomerRepository {
    Customer save(Customer customer);
    boolean existsByEmail(String email);
    Optional<Customer> findByEmail(String email);
    Optional<Customer> findById(UUID id);
}
```

```java
package com.example.app.customers.infrastructure.repository.postgres;

import java.util.Optional;
import java.util.UUID;
import org.springframework.data.jpa.repository.JpaRepository;

interface CustomerBaseJpaRepository extends JpaRepository<CustomerJpaEntity, UUID> {
    boolean existsByEmail(String email);
    Optional<CustomerJpaEntity> findByEmail(String email);
}
```

```java
package com.example.app.customers.infrastructure.repository.postgres;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import java.util.UUID;

@Entity
@Table(name = "customers")
class CustomerJpaEntity {
    @Id
    private UUID id;
    private String email;
    private String name;
}
```

```java
package com.example.app.customers.infrastructure.repository.postgres;

import com.example.app.customers.domain.Customer;
import com.example.app.customers.domain.CustomerRepository;
import java.util.Optional;
import java.util.UUID;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Repository;

@Repository
@RequiredArgsConstructor
class CustomerJpaRepository implements CustomerRepository {
    private final CustomerBaseJpaRepository jpa;

    @Override
    public Customer save(Customer customer) {
        return toModel(jpa.save(toEntity(customer)));
    }

    @Override
    public boolean existsByEmail(String email) {
        return jpa.existsByEmail(email);
    }

    @Override
    public Optional<Customer> findByEmail(String email) {
        return jpa.findByEmail(email).map(this::toModel);
    }

    @Override
    public Optional<Customer> findById(UUID id) {
        return jpa.findById(id).map(this::toModel);
    }

    private CustomerJpaEntity toEntity(Customer model) {
        // map fields from domain model to JPA entity
    }

    private Customer toModel(CustomerJpaEntity entity) {
        // map fields from JPA entity to domain model
    }
}
```
