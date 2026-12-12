---
name: debugging-performance
description: Root-cause debugging, JVM profiling, memory leaks, concurrency, latency,
  throughput and observability.
disable-model-invocation: true
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Debugging and performance
- Establish expected/actual behavior, reproduction, timeline, scope, environment and baseline. Read relevant logs, stack traces, metrics and diffs provided by user; request sanitized evidence. Separate hypothesis from confirmed cause; choose the cheapest discriminating experiment.
- For JVM work consider thread dumps, heap histograms, JFR/JMC, allocation/GC, blocked threads, pool saturation and retained references. Use OTel/Grafana/Prometheus metrics when available. Never collect sensitive dumps or access production automatically. Identify resource leaks, unbounded caches/queues, lock contention, connection leaks and retry storms.
- Measure throughput, latency distributions (p50/p95/p99), error rate, CPU, memory and saturation using equivalent workload and environment. Do not confuse correlation with cause or microbenchmark wins with system-level wins. Consider algorithmic complexity and allocation behavior; use representative tests and controlled warmup where needed.
- Reproduce with a regression test before fixing where feasible. Propose minimal root-cause changes, run user-controlled verification and compare before/after evidence; report trade-offs and uncertainty. Avoid speculative JVM flags or blanket optimization. Request stronger reasoning for difficult concurrency or unclear failure.
