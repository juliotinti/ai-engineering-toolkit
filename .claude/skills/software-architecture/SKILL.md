---
name: software-architecture
description: Design, implement, test, and review maintainable software using Hexagonal Architecture (Ports and Adapters), Domain-Driven Design (DDD), SOLID, explicit dependency boundaries, aggregates, value objects, and pragmatic architectural trade-offs. Use when designing or changing backend services, domain models, use cases, ports, adapters, or reviewing architecture.
---

# Software Architecture

## Core Principles

- Prefer Hexagonal Architecture (Ports & Adapters) for applications with meaningful business logic.
- Follow SOLID, DRY, KISS, and YAGNI principles.
- Favor composition over inheritance, except when inheritance provides a clear and justified abstraction.
- Keep business logic independent of frameworks, databases, transport protocols, and external services.
- Prefer explicit dependencies, cohesive modules, and clear contracts.
- Adapt architectural complexity to functional and non-functional requirements.
- Preserve existing architectural conventions unless a change is explicitly required or approved.

## Domain Layer

- Keep the domain independent of application, infrastructure, and external frameworks.
- Model business concepts using entities, aggregates, value objects, domain services, and domain events where appropriate.
- Encapsulate business rules and state transitions inside domain objects rather than controllers or application services.
- Define aggregate boundaries around business invariants and transactional consistency requirements.
- Modify aggregate state through intention-revealing methods; avoid exposing mutable internal state or unrestricted setters.
- Reference other aggregates by identity when appropriate instead of building large object graphs.
- Prevent invalid domain states at construction time and during state transitions.

### Aggregate Roots

- For non-trivial domains with shared aggregate behavior, use an abstract `AggregateRoot` base class extended by concrete aggregates.
- The base class should provide, where applicable:
  - Typed identity and identity access.
  - Domain-event recording through `raise(event)` and retrieval through `pullEvents()` or equivalent methods.
  - Reusable invariant-checking mechanisms.
- Concrete aggregates must define and enforce their own business invariants.
- Do not allow callers to mutate the aggregate's internal event collection.
- Define whether pulling events clears the recorded collection; ensure persistence and event handling remain safe on failure or retry.
- Do not perform I/O, publish messages, or access repositories directly from aggregates.
- Do not introduce a base aggregate class solely for architectural consistency when no meaningful behavior is shared.

### Value Objects

- Prefer immutable Value Objects for meaningful domain concepts rather than primitive types.
- Examples include:
  - Typed identifiers (e.g., `OrderId`, `CustomerId`).
  - Money, including amount and currency.
  - Business dates, time ranges, and periods.
  - Statuses and valid state transitions.
  - Quantities, percentages, and measurements.
- Validate values at construction time and use value-based equality.
- Use appropriate native types, enums, or records when they express the domain adequately.
- Avoid wrapping every primitive without a meaningful semantic, validation, or type-safety benefit.
- For monetary calculations, use exact decimal or integer minor-unit representations with explicit currency and rounding rules; avoid binary floating-point arithmetic.

## Application Layer

- Implement use cases and command/query handlers that orchestrate domain behavior.
- Depend on domain abstractions and ports (interfaces) for external capabilities, never concrete infrastructure implementations.
- Keep business rules inside the domain; application services coordinate execution.
- Define explicit transaction boundaries around use cases and consistency requirements.
- Handle application-level validation, authorization, and orchestration.
- Consider idempotency for retried commands and duplicate messages.
- Use application commands, queries, and result models to avoid coupling use cases to transport DTOs or persistence models.
- Separate commands and queries when useful, without introducing full CQRS unless justified.

## Ports and Adapters

### Ports

- Define ports according to the needs of the application or domain, not the capabilities of a particular framework or vendor.
- Inbound ports represent operations exposed by the application, where explicit interfaces add value.
- Outbound ports represent required external capabilities, such as persistence, payments, messaging, clocks, and external APIs.
- Place outbound port contracts in the inner layer that owns the abstraction.
- Keep port contracts cohesive and independent of infrastructure-specific types.
- Do not create interfaces for every class; introduce them at meaningful architectural boundaries or genuine extension points.

### Inbound Adapters

- Expose use cases through REST, GraphQL, gRPC, message consumers, CLI interfaces, or other delivery mechanisms.
- Keep controllers and consumers thin.
- Validate external input at system boundaries and translate transport DTOs into application commands or queries.
- Translate application results and errors into appropriate transport responses.
- Do not embed business rules or persistence logic in inbound adapters.

### Outbound Adapters and Infrastructure

- Implement outbound ports through infrastructure adapters for persistence, external APIs, messaging, caching, and file storage.
- Keep framework-specific configuration and integration details in infrastructure or the composition root.
- Translate infrastructure failures into appropriate application-facing errors.
- Do not leak ORM models, database clients, HTTP clients, or broker-specific types into the domain.
- Introduce separate persistence models and mapping when needed to maintain domain independence; avoid redundant mapping where a simpler approach preserves the same boundaries.
- Apply timeouts, retries, circuit breakers, and observability at appropriate integration boundaries based on requirements.

## Dependency Rules

- Source-code dependencies must point inward.
- Domain must not import application or infrastructure.
- Application may depend on domain and inner-layer port contracts, but not concrete infrastructure.
- Adapters depend on application ports and domain contracts as needed.
- Wire concrete adapters to ports using dependency injection at the composition root.
- Avoid circular dependencies and hidden global dependencies.
- Distinguish compile-time dependency direction from runtime control flow: an inner use case may call an external capability through an inner-owned port.

## Domain Events and Consistency

- Use domain events to represent meaningful business facts that have already occurred.
- Record immutable domain events within aggregates when appropriate.
- Distinguish internal domain events from external integration events and their public contracts.
- Coordinate event handling with transaction boundaries and avoid publishing externally before the relevant state is durably committed.
- Use a Transactional Outbox when reliable atomic persistence of business changes and integration-event records is required.
- Assume duplicate delivery is possible in at-least-once messaging systems and design idempotent consumers when required.
- Do not introduce event-driven architecture or Event Sourcing merely because domain events exist.

## Testability

- Unit-test domain behavior, invariants, valid and invalid transitions, and Value Object validation.
- Test application use cases with fake or mocked outbound ports.
- Integration-test infrastructure adapters and persistence behavior against realistic dependencies where appropriate.
- Test inbound adapter contracts, input validation, and error mapping.
- Cover transaction failure, duplicate commands, concurrency, and event delivery behavior when relevant.
- Verify architectural dependency rules using automated checks when they add value (e.g., ArchUnit for Java).
- Prefer behavior-based tests over assertions on implementation details.

## Agent Collaboration

### Planner

- Inspect the existing architecture before proposing changes.
- Identify domain concepts, aggregate boundaries, invariants, use cases, ports, and transaction boundaries.
- Explain important design trade-offs and justify any new abstraction or architectural pattern.
- Define an incremental implementation plan that respects existing conventions and task constraints.

### Tester

- Derive tests from business requirements, invariants, use-case contracts, and architectural boundaries.
- Cover edge cases, invalid transitions, failure modes, and relevant non-functional requirements.
- Prefer tests that remain valid when internal implementations change.

### Coder

- Implement the approved design and preserve the agreed dependency direction.
- Keep domain logic independent of framework and infrastructure details.
- Follow existing project conventions and avoid introducing unapproved architectural changes or unnecessary abstractions.
- Run the relevant tests and report unresolved failures or architectural deviations.

### Review

- Check dependency direction, aggregate invariants, port ownership, transaction boundaries, and separation of responsibilities.
- Identify misplaced business logic, excessive coupling, primitive obsession, infrastructure leakage, and unnecessary complexity.
- Evaluate correctness and maintainability before stylistic preferences.
- Report actionable findings with their impact and suggested resolution.

## Pragmatic Architecture

- Prefer the simplest architecture that satisfies the requirements.
- Do not introduce microservices, CQRS, Event Sourcing, distributed transactions, or messaging without a concrete justification.
- Do not force aggregates, Value Objects, repositories, interfaces, or layers into simple CRUD operations when they provide no meaningful benefit.
- For time-boxed tasks, prioritize working behavior, correctness, tests, and clear boundaries over architectural completeness.
- Add abstractions only when they improve domain modeling, dependency isolation, testability, or maintainability.
- Document significant architectural decisions, assumptions, and trade-offs.
- Complement language-specific, distributed-systems, data, security, and performance skills without duplicating their responsibilities.
- Follow the existing agent workflow and permission boundaries. This skill does not grant additional permissions or authorize modifications to protected configuration files.
