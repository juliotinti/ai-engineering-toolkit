# ADR Template
 
Use this exact structure for every ADR file (`adr/000N-<short-title>.md`). Number sequentially starting at 0001.
 
```markdown
# ADR 000N: <Decision title, phrased as the decision made — e.g. "Use PostgreSQL over MongoDB for primary data store">
 
## Status
Proposed | Accepted | Superseded by ADR-000X
 
## Context
What forces are at play — technical, scale, team, timeline constraints — that make this decision necessary. 2-4 sentences. Someone reading only this section should understand why a decision was needed at all.
 
## Decision
The decision, stated plainly in one or two sentences. No hedging — this is what was decided.
 
## Alternatives Considered
- **Alternative A** — what it is, and the specific reason it was not chosen (not "it's worse," but the concrete trade-off).
- **Alternative B** — same.
 
List at least one real alternative. An ADR with no alternatives considered usually means the trade-off wasn't actually thought through.
 
## Consequences
What this decision makes easier, and what it makes harder or forecloses. Include operational consequences (what the team now needs to know/maintain), not just technical ones.
 
## Revisit When
The condition under which this decision should be reconsidered (a scale threshold, a team change, a new requirement). Not every ADR needs this, but most do — it's what keeps the doc from becoming stale dogma.
```
 
### Example
 
```markdown
# ADR 0003: Use Redis-backed queue (RQ) instead of Kafka for background jobs
 
## Status
Accepted
 
## Context
The app needs to send confirmation emails and process image uploads asynchronously so these don't block the request/response cycle. Expected volume is under 10k jobs/day at launch, with no current requirement for multiple independent consumers replaying the same event stream.
 
## Decision
Use RQ (Redis Queue) for background job processing, backed by the same Redis instance already used for caching.
 
## Alternatives Considered
- **Kafka** — provides durable replay and supports multiple independent consumer groups, but adds a separate infrastructure component to operate and monitor for a workload that doesn't need replay or fan-out to multiple services yet.
- **Celery + RabbitMQ** — more mature ecosystem for complex routing, but RabbitMQ is another service to run; RQ reuses the existing Redis instance with less operational surface for this project's current needs.
 
## Consequences
Simpler infra: one fewer service to run and monitor at launch. Jobs are not durably replayable if Redis data is lost between persistence snapshots — acceptable for email/image jobs which can be safely re-triggered, not acceptable if job types expand to include financial transactions.
 
## Revisit When
Job volume exceeds ~100k/day, or a requirement emerges for multiple services to independently consume the same event (fan-out), or job durability becomes a hard requirement.
```
