---
name: distributed-systems
description: Microservices, Kafka, event-driven architecture, Camunda/BPMN, reliability,
  integration and consistency.
disable-model-invocation: true
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Distributed systems and workflows
- Start from business invariants, ownership, latency/throughput requirements and failure semantics; avoid unnecessary microservices, brokers, caches or distributed transactions. Identify synchronous vs asynchronous boundaries and where consistency is required.
- For Kafka, examine keys/partitioning, consumer groups, ordering scope, offset commits, retries, poison messages and replay. Assume duplicate delivery unless guarantees are proven end-to-end; separate producer/broker guarantees from business side effects. Use idempotency, unique constraints or transactional inbox/outbox when justified. Discuss schema evolution and compatibility.
- For BPMN/Camunda, inspect actual engine version and BPMN conventions. Distinguish synchronous/async continuations, jobs, retry/incident handling, transaction boundaries, timers, compensation and correlation keys. Avoid holding engine threads on slow external calls. Test failure, restart and duplicate events; never assume exactly-once execution.
- Bound timeouts, retry budgets and queues; use jitter/backoff and circuit breakers only with clear semantics. Discuss load shedding/backpressure and observable failure. Avoid retry storms and unbounded fan-out. For payments/external mutations verify ambiguous outcomes and reconciliation instead of blindly retrying.
- Trace sequence and failure paths; consider contract tests, duplicate/out-of-order delivery, partial failure, restart and backward-compatible rollout. Use quantitative estimates only with supplied assumptions.
