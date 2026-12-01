---
name: "project-design-docs"
description: "Use when starting a new software project: asks clarifying questions with recommendations, sets a scale tier, makes system design decisions, and writes the full planning doc set."
---

# Project Design Docs

Turn a project idea into a complete, consistent set of planning documents (PRD, design, architecture, tech stack, DB schema, API spec, CLAUDE.md, etc.) where every technical choice is backed by system design reasoning and sized to the project's real scale.

Trigger phrases: "start a new project", "create the docs for my project", "plan this project", "PRD / architecture / API spec / DB schema for X", "set up CLAUDE.md for a new project".

## Core rules

1. **Right-size everything.** Every recommendation is tied to the project's scale tier (Phase 2). Never add Kafka, sharding, microservices, multi-region, or Kubernetes below the tier that needs them. KISS and YAGNI win by default; document the upgrade path instead of building it.
2. **Decide before you write.** Run the decisions (Phase 4) first, then write documents from those decisions. Documents must never contradict each other.
3. **Every choice has a reason.** Each major choice records: options considered, trade-off, choice, why, and what would change at the next tier.
4. **Ask, but always recommend.** Ask clarifying questions in rounds, each with a recommended option first labelled "(Recommended)" and a one-line reason. Never ask what the user already answered or what can be inferred.
5. **Numbers over adjectives.** Non-functional requirements get numbers (p95 latency, peak QPS, uptime %, data size, RPO/RTO). If unknown, propose a number and mark it as an assumption.
6. **Owner defaults:** do not suggest n8n for automation. Do not default to any language or backend framework (Python/FastAPI included); choose the stack per project on its merits (requirements, ecosystem, team skills, hosting target) and record the reason and rejected alternatives. Use plain, direct writing; no em dashes in generated documents.
7. **Comprehensive documents, always.** Every document is complete and detailed, never a short summary or outline, at every tier. The tier limits how complex the *system* is (how many components, services and datastores), never how thorough the *documents* are. A Tier 0 personal tool still gets fully detailed documents; they simply describe a smaller system. See the comprehensiveness rule under Per-document checklists.

## Workflow

### Phase 1: Clarify (round 1)

Read everything the user gave (idea, notes, repo, earlier chats). Then ask up to 4 questions with the AskUserQuestion tool (plain text if unavailable). Skip any already answered. Each question offers 2 to 4 options, recommended first.

Round 1 candidates (pick the most decision-relevant):
- **Purpose:** Personal tool / Portfolio showcase / Real product with users / Internal team tool. (Recommend based on context; for job-search portfolio work recommend "Portfolio showcase".)
- **Expected users and load:** Just me / Under 1k daily users / 1k to 1M / Over 1M. (Recommend the smallest honest answer.)
- **Output format:** Editable docs (Recommended: easy to edit, export to .docx/PDF/Markdown later) / .docx files / Markdown files in `/docs` of the repo.
- **Hard constraints:** existing stack, required cloud, budget ceiling, deadline, compliance (HIPAA, GDPR, PCI).

### Phase 2: Set the scale tier

Take the **highest** tier triggered by any row. State the tier and the deciding factor in one line, and confirm with the user if it is borderline.

| Signal | Tier 0: Personal / local | Tier 1: Small multi-user | Tier 2: Growing product | Tier 3: Large distributed |
| --- | --- | --- | --- | --- |
| Users | 1 to a few | Up to ~1k DAU | 1k to 1M DAU | Over 1M DAU |
| Peak QPS | Under 1 | Under 50 | 50 to 5,000 | Over 5,000 |
| Data | Under 10 GB | Under 100 GB | 100 GB to 10 TB | Over 10 TB |
| Availability need | Best effort | ~99% | 99.9% | 99.95% or higher, multi-region |
| Team | 1 | 1 to 3 | 3 to 15 | Many teams |
| Sensitivity | Own data | Others' personal data | Payments/health/PII at scale | Regulated, global |

**Showcase flag:** for portfolio projects, build at the honest tier (usually 0 or 1) but add an "Upgrade path to Tier 2/3" section in the architecture doc. This shows design depth without over-engineering the code.

### Phase 3: Requirements and estimates (round 2 questions if needed)

1. Functional requirements: user stories plus an explicit **out-of-scope** list.
2. Non-functional requirements with numbers (latency percentile at a stated load, availability, durability, data retention, security/privacy).
3. Capacity estimate (always do it, even at Tier 0, with every step of the arithmetic shown and each input marked as known or assumed):
   - avg QPS = DAU x requests per user per day / 86,400
   - peak QPS = avg x 2 to 10 (state the multiplier)
   - storage/year = writes per day x size x 365 x replication factor
   - bandwidth = QPS x payload size
   - concurrency = peak QPS x latency (Little's law). Never treat DAU as concurrent users.
   - cost per request = sum of paid calls per request (LLM calls x tokens x price, third-party APIs); daily cost at target usage and at launch peak = requests per day x cost per request. Any budget cap or quota must cover launch-day usage from the PRD's own targets, or the PRD must say the cap will throttle it.
4. Read/write ratio and the access patterns (which queries run most often).

Round 2 candidates (ask only if they change a decision): deployment target (Local / Single cloud VM or PaaS (Recommended for Tier 1) / Serverless / Kubernetes (Tier 3 only)), cloud provider, preferred languages/frameworks, data sensitivity, budget per month.

### Phase 4: Make the design decisions

Work through every guide below that applies. For each decision write a short record:

```
Decision: <what>
Options: <A, B, C>
Choice: <B>
Why: <reason tied to tier, NFRs, access pattern>
Trade-off accepted: <what we give up>
Revisit when: <trigger, e.g. peak QPS > 500 or second region needed>
```

When a decision is genuinely the user's call (cloud vendor, paid service, language), ask with a recommendation. Otherwise decide and record it.

**Feasibility check (after all decisions):** for every behaviour the requirements make configurable or controllable (schedules, intervals, pause/resume, manual triggers, limits, feature flags, model choice), confirm the chosen infrastructure can actually do it at runtime. Example: a platform cron job has a fixed schedule set at deploy time, so an admin-editable interval needs a DB-stored schedule plus a frequent tick (cron every few minutes or a worker loop) that checks it. Fix the design, not the requirement, unless the user agrees to drop it.

### Phase 5: Write the documents

Use the document matrix to pick documents, then the per-document checklists and the comprehensiveness rule. Write each document in full; for long documents, build them section by section (outline first, then each section) rather than in one pass, so no section gets cut short. Write in this order so later docs reuse earlier decisions: PRD, Technical Design, System Architecture, Tech Stack, Database Schema, API Specification, Component Map, File/Folder Structure, UI/UX Wireframes, Data Extraction Spec, Environment/Config, Coding Conventions, tier extras, then CLAUDE.md and AGENTS.md last (they summarise everything).

### Phase 6: Review pass

Run the review checklist at the end of this skill across the whole set, fix issues, then deliver with one line per document.

## Document matrix by tier

Y = create, S = section inside another doc (written at the same depth as a standalone document, just not a separate file), C = conditional (only if the project has it), - = skip.

| Document (file name) | T0 | T1 | T2 | T3 |
| --- | --- | --- | --- | --- |
| Product_Requirement_Document | Y | Y | Y | Y |
| Technical_Design_Document | Y (merged with architecture) | Y | Y | Y |
| System_Architecture | S | Y | Y | Y |
| Tech_Stack | Y | Y | Y | Y |
| Database_Schema | Y | Y | Y | Y |
| API_Specification | C (if any API) | Y | Y | Y |
| Component_Map | - | Y | Y | Y |
| File_Folder_Structure | Y | Y | Y | Y (per service) |
| UIUX_Wireframes | C (if UI) | C | C | C |
| Data_Extraction_Specification | C (if ingestion/scraping/ETL) | C | C | C |
| Environment_Config_Reference | Y | Y | Y | Y |
| Coding_Conventions | Y | Y | Y | Y |
| Test_Strategy | S | S | Y | Y |
| Security_and_Threat_Model | S | S | Y | Y |
| Capacity_and_Scaling_Plan | S | S | Y | Y |
| Observability_and_SLOs | - | S | Y | Y |
| Deployment_and_Disaster_Recovery | - | S | Y | Y |
| Architecture Decision Records (one per major decision) | - | - | S (in DECISIONS.md) | Y |
| CLAUDE.md and AGENTS.md | Y | Y | Y | Y |

CLAUDE.md, AGENTS.md always go out as Markdown files for the repo root, whatever format the other documents use.

## Decision guides

### Architecture style

| Tier | Default | Move up when |
| --- | --- | --- |
| 0 to 1 | Monolith or modular monolith (clear module boundaries, one deploy) | Teams block each other on deploys, or one module needs very different scaling |
| 2 | Modular monolith plus a few extracted services (e.g. async workers) | Independent team ownership is needed |
| 3 | Microservices by business capability, API gateway, service discovery | |

Serverless fits spiky, event-triggered, low-steady-load work (cold starts, time limits, vendor lock-in). Keep the compute tier stateless at every tier; push state to the DB/cache.

### Data store selection

| Need | Choose | Tier note |
| --- | --- | --- |
| Relational data, joins, transactions, money | PostgreSQL (SQLite at Tier 0) | Default choice at every tier |
| Flexible documents, evolving schema | PostgreSQL JSONB first; MongoDB if documents dominate | |
| Cache, sessions, counters, rate limits, leaderboards | Redis (in-process dict/LRU at Tier 0) | |
| Huge write-heavy time/event data | Cassandra / DynamoDB / ClickHouse | Tier 2+ only |
| Graph traversals | Neo4j (or recursive SQL at small scale) | |
| Vector search | pgvector or Chroma at T0-1; dedicated vector DB at T2+ | |
| Metrics/time series | TimescaleDB / InfluxDB / Prometheus | |
| Files, media, backups | Object storage (S3, local folder at T0); metadata in DB | |
| Full-text search | Postgres FTS at T0-1; Elasticsearch/OpenSearch at T2+ | |
| Global SQL at scale | Spanner / CockroachDB | Tier 3 only |

Always state: ACID vs BASE need, isolation level for critical transactions, read/write ratio.

### Scaling the data tier

| Step | When | Notes |
| --- | --- | --- |
| Indexes + query tuning + connection pooling | Always first | Sargable predicates, no SELECT *, kill N+1 |
| Cache in front of DB | Read-heavy hot keys | Cache-aside default |
| Read replicas (async) | Reads outgrow primary | Handle replication lag: read-your-writes by routing a user's reads to primary after their write |
| Vertical scale primary | Writes grow | Cheapest next step |
| Partitioning (same server) | Big tables, time-based data | Partition pruning |
| Sharding | Writes or size exceed one node (Tier 3, sometimes 2) | Shard key: high cardinality, even load, matches main query, immutable; use consistent hashing with virtual nodes or a directory |

Replication is not backup. Leaderless/quorum stores: choose W + R > N for read-after-write overlap.

### Consistency and CAP (decide per data type)

- During a network partition a replicated system chooses consistency (CP) or availability (AP). When healthy, it still trades latency vs consistency (PACELC).
- Money, inventory, bookings, identity, locks: strong consistency (single leader SQL, transactions, unique constraints).
- Feeds, likes, counters, analytics, recommendations: eventual consistency is fine.
- Name the user-visible guarantee needed: read-your-writes, monotonic reads, causal order.

### Caching

| Strategy | Use when |
| --- | --- |
| Cache-aside (default) | General reads; on write update DB then delete the cache key |
| Write-through | Must read fresh right after write |
| Write-back | Write-heavy counters, tolerate small loss |
| Write-around | Data written once, rarely read |

Also decide: TTL per key type (with random jitter), eviction (LRU default), stampede protection (single-flight lock), penetration (negative cache or Bloom filter), hot keys (local cache or replicas). Tier 0: in-process LRU is enough. CDN for static assets from Tier 1 if there is a public web UI.

### Communication

| Need | Choose |
| --- | --- |
| Caller needs the answer now | Sync REST (public) or gRPC (internal, Tier 2+) |
| Slow work, retries, spikes | Queue: in-process background tasks or a lightweight job queue for the chosen stack (e.g. Celery/RQ, BullMQ, Sidekiq) at T0-1; SQS or RabbitMQ at T2; Kafka when you need replay, high throughput, or many consumers (T2-3) |
| One event, many independent reactions | Pub/sub / events |
| Multi-service write | Saga (orchestration preferred for clarity) + transactional outbox for reliable publishing |
| Server push only | Server-Sent Events (also good for LLM token streaming) |
| Two-way real time | WebSocket (plan connection registry and reconnect at T2+) |
| Can't hold connections | Long polling |

Queues: at-least-once delivery plus idempotent consumers, retries with exponential backoff and jitter, dead-letter queue, ack after commit, order only within a partition key.

### Load balancing and resilience

- Tier 0: none. Tier 1: PaaS or single reverse proxy (NGINX/Caddy) with health checks. Tier 2+: managed L7 load balancer, least-connections for long connections, 2+ instances across zones.
- Every outbound call: timeout, bounded retries with backoff, circuit breaker for flaky dependencies (Tier 1+), graceful degradation for non-critical features.
- Availability math: dependencies in series multiply (0.999 x 0.999 = 99.8%); redundancy in parallel: 1 - (1 - a)^n.

### API design

- Style: REST + JSON by default; GraphQL only if many clients need different shapes; gRPC internal.
- Versioning (`/v1`), consistent error body (`code`, `message`, `details`, `request_id`), correct status codes (400, 401, 403, 404, 409, 422, 429, 5xx).
- Cursor pagination for lists; idempotency keys on POSTs that create money/orders/side effects.
- Rate limiting at Tier 1+ (token bucket per user/API key, Redis-backed at Tier 2+), return 429 with Retry-After.
- Long tasks: 202 Accepted + status endpoint or webhook.

### Security and privacy

- AuthN: OIDC / managed auth provider (Auth0, Cognito, Supabase, Clerk) from Tier 1; none or local-only binding at Tier 0. OAuth 2.0 is for authorization/delegation, OIDC for login.
- AuthZ: RBAC default, ABAC if rules depend on attributes; enforce in the service, not only the UI.
- Tokens: short-lived access JWT + refresh token; plan revocation.
- TLS everywhere; encryption at rest; secrets in env/secret manager, never in code; least privilege; parameterized queries; input validation; audit logs for sensitive actions (Tier 2+).
- LLM projects: prompt injection handling, PII redaction before sending to third-party models, store API keys server-side only.
- Cookie-based auth (including anonymous session cookies): add CSRF protection on mutating requests (custom header check or CSRF token, plus SameSite), and set the cookie domain so web and API share a registrable domain.
- Public launch with anonymous access to paid features: add bot protection (e.g. Turnstile or CAPTCHA) on the first expensive action, plus hashed-IP rate limits.

### Observability

- Tier 0: structured logs to file. Tier 1: structured JSON logs + error tracking (Sentry). Tier 2+: metrics (RED: rate, errors, duration; USE for resources), distributed tracing with OpenTelemetry and correlation IDs, SLOs with error budgets and alerts. LLM apps: trace prompts/tool calls (LangSmith or OpenTelemetry).

### Deployment, testing, DR

- Deploy: Tier 0 local/Docker Compose; Tier 1 PaaS or single VM with CI; Tier 2 containers on managed service, blue-green or canary; Tier 3 Kubernetes, canary with automatic rollback, multi-region.
- Tests: unit and integration always; fakes for every paid or external dependency and a demo/fixture dataset at every tier; contract tests between services at Tier 2+; load test to 2x estimated peak at Tier 2+; chaos/failure drills at Tier 3.
- Backups and DR: state RPO and RTO. Tier 0-1: automated backups + tested restore (backup and restore strategy). Tier 2: pilot light or warm standby. Tier 3: warm standby or active-active. Follow 3-2-1 backups.

### AI / LLM applications

- Count model calls per user request and justify each one; every extra call adds latency and cost. Write a latency budget per step (e.g. retrieval 300 ms, first token 2 s) that adds up to the NFR.
- Keep a prompt inventory: id, model tier (fast vs strong), purpose, input, output schema, version stored with outputs.
- Use structured output for anything the code acts on (ids, classifications); validate ids against the candidate set and drop or retry on invalid ones. Render links, names and facts from the database, never from model text.
- Mark generated fields as sourced, inferred or unknown (provenance per field).
- Streaming: decide what happens when the client disconnects mid-answer (finish and persist, then let the client fetch the result) and how retries replay a finished answer (idempotency key).
- Treat retrieved content and user input as untrusted (prompt injection): delimit it and instruct the model not to follow instructions inside it.
- Provide fake providers (deterministic LLM and embedding fakes) and a small demo or fixture dataset so tests, CI and local development run without paid keys.
- Keep a gold evaluation set (20 to 50 questions with expected results) and track it per release.
- Cost controls: per-user and per-IP limits, a global daily budget sized by the Phase 3 cost estimate, and a separate budget for background enrichment jobs.

### Low level design

- Model entities from nouns, methods from verbs; prefer composition over inheritance; depend on interfaces and inject implementations (SOLID).
- Pattern picks: Strategy (swappable rules/providers), State (lifecycles like orders), Observer (notifications/events), Factory (creating provider clients), Adapter (wrapping third-party SDKs), Repository (data access), Decorator (adding retry/caching/logging), Command (undo, job queue), Builder (complex configs). Avoid global Singletons; use DI-managed single instances.

### Useful numbers

RAM read ~100 ns, SSD read ~100 us, same-datacenter round trip ~0.5 ms, Redis GET over network ~0.2 to 1 ms, simple indexed Postgres query ~1 to 5 ms, cross-continent round trip ~80 to 150 ms. 99.9% uptime = 43 min/month; 99.99% = 4.3 min/month.

## Per-document checklists

**Comprehensiveness and depth rule (applies to every document):** write each document so a coding agent can implement it without guessing and without asking questions. That means:

- Every item in the document's checklist below is present and filled in; nothing is left as "TBD" without being listed as an open question with a proposed default.
- Concrete algorithms with thresholds and limits, exact schemas and payloads (with full JSON or DDL examples), state machines for anything with a lifecycle (jobs, runs, orders, sessions), every edge case and failure state named with its handling, and exact UI copy for errors and empty states.
- Tables for anything compared or enumerated, step-by-step lists for every flow, diagrams (Mermaid) for architecture, data model and key sequences.
- Rationale next to each choice, with rejected alternatives.
- Summaries, outlines and "see other doc" stubs are not acceptable as the content of a section. Cross-reference other documents for consistency, but each document must stand on its own.
- More detail never means more components: never add infrastructure the tier does not need.

Typical length for a complete document (a guide to catch documents that are too thin, not a target to pad toward; a larger or more complex project goes well beyond these):

| Document | Typical minimum |
| --- | --- |
| Product_Requirement_Document | 3,000 words |
| Technical_Design_Document (with architecture) | 5,000 words |
| System_Architecture (when separate) | 2,500 words |
| Tech_Stack | 1,500 words |
| Database_Schema | 3,000 words |
| API_Specification | 3,000 words |
| Component_Map, File_Folder_Structure, Environment_Config_Reference, Coding_Conventions | 1,500 words each |
| UIUX_Wireframes, Data_Extraction_Specification | 2,000 words each |
| Tier extra documents (Test, Security, Capacity, Observability, Deployment/DR) | 1,500 words each |
| CLAUDE.md and AGENTS.md | 2,500 words each |

If a document comes out well under its typical minimum, re-check it against its checklist and this rule and expand the thin sections before delivering.

**Product_Requirement_Document:** problem, target users, goals and success metrics, user stories, functional requirements, NFRs with numbers, out of scope, assumptions, open questions, scale tier and why.

**Technical_Design_Document:** overview, chosen approach, key flows (step lists), decision records from Phase 4, capacity estimate including cost per request and daily cost at launch, risks, upgrade path to next tier. Plus detailed implementation sections for every critical flow: step-by-step logic with thresholds (e.g. retrieval sizes, retry counts, truncation guards), state machines for background runs and jobs (including stuck-run detection), external adapter interfaces (data sources, model providers) with their fake implementations, and the algorithm for any non-trivial UI behaviour (animations, virtualization, streaming client, focus management). For AI apps, the prompt inventory and latency budget from the AI guide.

**System_Architecture:** component diagram (clients, edge, services, data stores, queues, external APIs), sync vs async edges labelled, data ownership per store, consistency choice per data type, single points of failure and how each is handled, scaling plan per component, "what changes at next tier" section.

**Tech_Stack:** table of layer, choice, version, reason, rejected alternatives with why rejected, tier fit.

**Database_Schema:** store per data type with reason, DDL or collection/node definitions, provenance and version columns for generated or imported data, protection for manual overrides (imports must not overwrite them), soft-delete or presence tracking instead of hard deletes for imported records, keys and constraints, indexes mapped to the queries they serve, ER diagram, transaction boundaries and isolation level, retention, migration approach, replication/partitioning/shard key only if tier needs it.

**API_Specification:** auth scheme (and CSRF rule for cookie auth), versioning, every endpoint (method, path, request, response JSON examples, errors), pagination, idempotency (including what a repeated key returns: replay of a finished result or attach to an in-progress one), rate limits, timeouts, webhooks/streams with the full event schema and order, and behaviour on client disconnect and retry.

**Component_Map:** frontend and backend components, responsibilities, dependency diagram, dependency rules (who may call whom).

**File_Folder_Structure:** full tree, purpose of each folder, where tests, configs, docs and scripts live.

**UIUX_Wireframes:** screens, element inventory per screen, interaction flows, empty/loading/error states.

**Data_Extraction_Specification:** per source: fields, formats, detection/incremental logic, rate limits, error handling, normalization rules.

**Environment_Config_Reference:** every env var (name, purpose, example, required?), config file structure, timeouts, retry counts, cache TTLs, pool sizes, feature flags, new-machine setup checklist. No real secrets.

**Coding_Conventions:** naming, structure, error handling (no silent failures), logging format with correlation IDs, testing rules, chosen design patterns and where they apply, commit/PR conventions.

**Tier extras:** Test_Strategy (levels, coverage targets, load test targets from estimates), Security_and_Threat_Model (assets, threats, controls), Capacity_and_Scaling_Plan (estimates, limits per component, scaling triggers), Observability_and_SLOs (SLIs, SLOs, alerts, dashboards), Deployment_and_Disaster_Recovery (environments, rollout strategy, rollback, backups, RPO/RTO, failover runbook).

**CLAUDE.md and AGENTS.md:** project summary and tier, architecture summary, tech stack, repo structure, conventions, locked-in decisions (do not re-decide), pointers to `/docs`, commands to run/test, and the two maintained files below. Also include: (1) a numbered list of invariants that must never break, each needing a test (e.g. no duplicate records, atomic publish, no invented facts, ownership isolation); (2) build milestones in order, each mapped to PRD requirement ids and doc sections, ending with green tests; (3) a "things you must not do" list (services not to add, data not to fabricate, scope not to build); (4) how to run with fakes and demo data without paid keys; (5) a definition of done per feature. Content is the same for both files, phrased for Claude Code and for Codex/other agents respectively.

### DECISIONS.md and FLOW.md (instructions placed in CLAUDE.md and AGENTS.md)

The coding agent creates and maintains these while coding.

**DECISIONS.md:** log meaningful decisions made during coding and why. Skip routine work already specified in `/docs`. Newest entry first:

```markdown
## YYYY-MM-DD: <short title>
**Context**: <problem or situation>
**Decision**: <what was decided>
**Alternatives considered**: <options and why rejected>
**Affects**: <files/modules>
```

**FLOW.md:** a maintained map of how the code executes. One section per entry point (CLI main, API startup, each key endpoint, scheduled jobs), each with the ordered call chain down to meaningful leaf calls, noting where branching happens and what decides the branch. Update whenever an entry point is added or a call chain changes.

## Review checklist (run before delivering)

- [ ] Every document uses the same tier, component names, data stores and versions.
- [ ] Every NFR has a number; capacity estimate includes peak, not just average.
- [ ] Nothing exceeds the tier (no unjustified Kafka, sharding, microservices, Kubernetes, multi-region).
- [ ] Every major choice has a decision record with a "revisit when" trigger.
- [ ] Each data type has a stated consistency need; money/inventory/identity are strongly consistent.
- [ ] Every single point of failure is named and either handled or accepted for this tier.
- [ ] Every external call has timeout, retry and failure behaviour; every queue consumer is idempotent with a DLQ.
- [ ] Indexes map to real queries; cache entries have TTL and an invalidation rule.
- [ ] API has auth, versioning, error format, pagination, idempotency where needed, rate limits from Tier 1.
- [ ] Secrets never appear in docs; security section exists at every tier.
- [ ] Backups and RPO/RTO stated.
- [ ] Feasibility check passed: every configurable or controllable behaviour in the requirements can actually be changed at runtime on the chosen infrastructure.
- [ ] Cost per request is estimated, and any budget cap or quota covers the PRD's own launch-day usage targets (or the PRD says it will throttle).
- [ ] AI apps: model calls per request justified, latency budget adds up to the NFR, prompt inventory present, outputs validated, client disconnect and retry behaviour defined.
- [ ] Cookie auth has CSRF protection; public anonymous access to paid features has bot protection.
- [ ] Fakes for external services and a demo dataset are specified so tests run without paid keys.
- [ ] Comprehensiveness rule met: every checklist item is present and detailed; critical flows have step-by-step logic with thresholds, lifecycles have state machines, failure states are named with handling; no section is only a summary or a pointer to another doc; any document well under its typical minimum length has been expanded.
- [ ] CLAUDE.md has invariants, build milestones, must-not list and definition of done.
- [ ] Common mistakes avoided: DAU used as concurrency; OAuth used as login (use OIDC); replication treated as backup; leaky bucket confused with token bucket; Redis Cluster described as consistent hashing (it uses 16,384 hash slots); dirty read confused with replication lag.
- [ ] CLAUDE.md and AGENTS.md reflect final decisions and include DECISIONS.md and FLOW.md instructions.

## Working unattended

If the user is not available to answer, take the recommended option for each open question, list every assumption at the top of the Technical Design Document under "Assumptions to confirm", and continue.

## Delivery

Deliver documents in the chosen format (editable docs by default, otherwise .docx or Markdown in `/docs`), CLAUDE.md and AGENTS.md as Markdown files. Deliver every document complete; never hand over a shortened or summary version to save time. Finish with one line per document and the top 3 open questions, if any.