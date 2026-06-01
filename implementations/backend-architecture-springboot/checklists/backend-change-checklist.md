# Backend Change Checklist

- [ ] Code is placed in the correct bounded context.
- [ ] Controller only handles transport concerns and delegates orchestration.
- [ ] Application service owns the use case flow.
- [ ] Domain model is free from infrastructure annotations and SDK types.
- [ ] External provider calls are isolated in infrastructure adapters.
- [ ] Persistence mapping does not leak JPA entities into application/domain code.
- [ ] Interfaces are used only for real boundaries or practical testing needs.
- [ ] DTOs live at the correct boundary.
- [ ] Error codes are stable and client-safe.
- [ ] Tests match the risk of the change.
- [ ] Local test command was run when applicable.
