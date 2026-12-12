---
name: backend-java
description: Java, Spring Boot, JVM, Maven/Gradle, REST/gRPC, domain design and service
  implementation.
disable-model-invocation: true
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Java and backend engineering
- Inspect actual JDK, Spring and dependency versions from the build; do not introduce incompatible APIs or assume a particular version. Match package structure and conventions. Prefer constructor injection, focused components and explicit dependencies; avoid needless interfaces and abstractions.
- Separate transport, domain rules and persistence where helpful; validate DTOs at boundaries, map errors consistently, avoid leaking internal entities or stack traces. Respect existing API versioning and backward compatibility; design pagination and idempotency only when required.
- Choose collections and algorithms by workload; use BigDecimal with explicit scale/rounding for monetary values; avoid floating-point money and accidental overflow. Consider immutability, thread safety, ownership of mutable state, executor bounds and cancellation. Avoid blocking on reactive/event-loop threads; close resources.
- Define transaction boundaries explicitly; understand Spring proxy/self-invocation and rollback semantics. Avoid N+1 and unbounded queries. Never keep DB transactions open across unnecessary remote calls. Check configuration binding, profiles, health and graceful shutdown.
- Follow existing JUnit/Mockito conventions; use real integration boundaries when behavior depends on Spring, serialization or persistence. Request the user's targeted Maven/Gradle test command and regression run; never claim execution without evidence.
- For Go, Kotlin or other backends use their idioms rather than porting Java patterns blindly; inspect actual toolchain and project conventions.
