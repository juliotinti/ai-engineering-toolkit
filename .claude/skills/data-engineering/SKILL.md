---
name: data-engineering
description: PostgreSQL, Cassandra, Elasticsearch, Redis, schema design, migrations,
  CDC and indexing.
disable-model-invocation: true
---

Follow the root engineering rules. Remain in the active role. This skill grants no new permissions. Do not invoke another role or edit automatically.

# Data engineering
- Identify source of truth, data ownership, invariants, access patterns, retention and consistency requirements. Do not pick a storage engine by popularity. Model SQL constraints and indexes by actual queries; Cassandra by partition/clustering keys and bounded partitions; Elasticsearch by search mappings, analyzers and index lifecycle; Redis by explicit TTL and invalidation rules.
- Check atomicity, isolation, lost updates, duplicate writes and concurrent requests. Avoid unbounded scans, N+1, hot partitions and caching authoritative balances or permissions without correctness guarantees. Evaluate query plans or supplied metrics before proposing tuning.
- For migrations, plan backward-compatible expand/contract, backfill, validation, rollout order and rollback limitations. Never run migration, destructive SQL or write to a live DB. Distinguish reversible application rollback from irreversible data changes.
- For CDC/indexing, handle initial snapshot, offsets, replay, duplicates, ordering, delete/tombstone events, mapping changes and eventual consistency. Preserve encryption/privacy boundaries; never expose keys or plaintext without an authorized design. Plan reconciliation and lag monitoring.
- Test constraints, transaction behavior, migration compatibility, query correctness and recovery with appropriate real integration tests. Run local integration checks against disposable test data where permitted; request sanitized evidence when blocked.
