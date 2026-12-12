# Optional architecture reference
Apply only relevant sections; examples are alternatives, not defaults. Do not assume cloud, database, cache or authentication requirements.

# Architecture Playbook — Detailed Checklist
 
This is the detail layer behind SKILL.md. Read the relevant section while writing each document — you don't need to read this whole file for every project, just the sections matching the doc you're currently writing.
 
## API Design
- Resource naming: nouns not verbs, consistent plural/singular convention, nesting depth kept shallow.
- Versioning: pick one approach (URL path `/v1/`, header, or content negotiation) and justify it — URL path is the simplest default for most projects.
- Pagination & filtering: cursor-based for anything that scales past a few thousand rows, offset-based is fine for small stable lists.
- Auth at the API boundary: how tokens/sessions are validated on every request, and what a 401 vs 403 means in this system.
- Rate limiting: per-user vs per-IP, what happens on limit breach (429 + Retry-After), and whether it's enforced at the app layer or a gateway.
- Error format: one consistent JSON error shape across every endpoint (code, message, optionally a request/correlation id).
- Idempotency: for any endpoint that creates/charges/sends something, whether idempotency keys are needed to survive retries.
## Data Layer
- Normalization level and why (3NF default, deliberate denormalization only where a specific read pattern demands it).
- Indexing: index the columns actually used in WHERE/JOIN/ORDER BY, not everything — note the write-cost trade-off of each index.
- Transactions: identify the operations that must be atomic and how transaction boundaries are drawn.
- Migrations: forward-only vs reversible, and how migrations run in CI/CD without downtime.
- N+1 avoidance: call out the access patterns likely to trigger N+1 queries and how they're avoided (eager loading, batching).
- At scale only: read replicas (read-heavy workloads), connection pooling (many short-lived connections), sharding/partitioning (data volume beyond a single instance) — state the trigger condition for each, don't add them speculatively.
## Caching
- Cache-aside is the sane default; only reach for write-through/write-behind with a specific justification.
- TTL strategy: short TTL for anything where staleness is costly, longer for expensive-to-compute/rarely-changing data.
- Invalidation: explicit invalidation on write beats relying on TTL alone for anything user-facing and mutable.
- What NOT to cache: anything where staleness could cause a security or correctness issue (permissions, balances) unless invalidation is airtight.
- Where sessions live if using Redis for session storage, and the fallback behavior if the cache is unavailable.
## Authentication & Security
- Session vs JWT vs OAuth2 — pick based on: do you need statelessness across services (JWT), simplicity for a single app (sessions), or third-party login (OAuth2)? These aren't mutually exclusive — e.g. OAuth2 for login, sessions or short-lived JWTs after.
- Password handling: bcrypt/argon2, never roll your own hashing, never log credentials.
- Token refresh & revocation: how a compromised token gets invalidated before natural expiry.
- CSRF: needed for cookie-based sessions, not needed for header-based bearer tokens — state which applies here and why.
- Session fixation: regenerate session identifiers on privilege change (login, role change).
- OWASP Top 10 walkthrough: at minimum address injection (parameterized queries), broken access control (authz checks on every resource access, not just authentication), and secrets management (never in code or env files committed to source control).
## Async, Queues & Background Work
- Identify what must NOT block the request/response cycle: email, notifications, heavy computation, third-party calls with unpredictable latency.
- Queue/broker choice: Redis-backed queues are simplest for small-to-mid scale; RabbitMQ for more complex routing; Kafka only when you need durable replay, multiple independent consumers, or very high throughput — state which of these apply before proposing Kafka.
- Worker model: how many workers, how they scale, what happens when a job fails repeatedly (dead-letter queue, alerting).
- Retry & backoff: exponential backoff with a max retry count for anything calling an external system.
## Testing Strategy
- Test pyramid shape appropriate to the project: more unit tests than integration, more integration than end-to-end.
- What gets mocked: external services and anything slow/non-deterministic; not the database in integration tests if that's what's being tested.
- Coverage as a signal, not a target to game — call out the critical paths (auth, payments, data mutations) that need tests regardless of overall coverage number.
- CI integration: tests run on every PR, merge blocked on failure.
## Containerization & Deployment
- Multi-stage Dockerfiles: build stage separate from runtime stage to keep images small and avoid shipping build tooling.
- Layer caching: order Dockerfile instructions so dependency installation is cached separately from application code copies.
- Docker Compose for local dev parity (app + db + cache + queue all runnable with one command).
- Target deployment environment named concretely (not "the cloud" — which provider, which compute model: VM, container platform, serverless).
## CI/CD
- Pipeline stages: lint → test → build → deploy, with each stage able to fail fast.
- Secrets: never in the repo, injected via the CI platform's secret store or a secrets manager.
- Zero-downtime deploys: rolling deploys, health checks before traffic cutover, and a rollback plan.
## Observability
- Structured (JSON) logs, not free-text, so they're queryable.
- Correlation/request IDs threaded through every log line for a given request, especially across async boundaries.
- Metrics: pick the handful that actually matter for this system (request latency p95/p99, error rate, queue depth, saturation) rather than instrumenting everything.
- Alerts: page on symptoms that need a human right now (error rate spike, queue backing up); dashboard-only for things worth knowing but not urgent.
## Cloud & Infrastructure
- Name a specific provider and specific services (e.g. "AWS: ECS Fargate + RDS Postgres + S3 + IAM roles per service") rather than staying abstract.
- Managed vs self-hosted: managed database/queue/cache by default for small teams — the operational cost of self-hosting rarely pays off before real scale.
- IAM: least-privilege roles per service, not one shared credential.
- Network boundaries: what's public (API gateway/load balancer) vs private (database, internal services) via VPC/security groups.
## Scalability & Reliability
- Horizontal vs vertical scaling: default to horizontal for stateless app servers; note what would need to change to make the app stateless if it isn't already.
- Load balancing and CDN use for static/cacheable content.
- SLOs/SLIs: define 1-3 that actually matter for this system's users (e.g. "99.5% of requests under 300ms"), not a boilerplate list.
- Circuit breakers and retry/backoff for calls to any external dependency that can be slow or down.
- Monolith-first rule: default to a modular monolith; propose services only where there's a specific reason (independent scaling needs, separate team ownership, genuinely different tech requirements) — write the reason down if microservices are chosen.
## Diagrams (Mermaid)
Include at minimum:
- A component diagram showing the app, database, cache, queue, and external dependencies.
- A sequence or flow diagram for the system's core request path (e.g. the primary user action end-to-end).
Keep diagrams focused on one concern each rather than one diagram trying to show everything.
