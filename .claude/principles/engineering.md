# Engineering Principles

## Architecture
- Start from business and non-functional requirements.
- Identify boundaries, ownership, dependencies.
- Prefer loosely coupled services with clear contracts.
- Avoid unnecessary microservices and distributed transactions.
- Size for actual workload, not hypothetical scale.
- Design observability in (logs, metrics, traces, alerts).
- State trade-offs explicitly.

## Distributed systems checklist
- Idempotency and duplicate requests
- Delivery guarantees (at-least-once / exactly-once myths)
- Retries with exponential backoff **and jitter**
- Timeouts, circuit breakers, bulkheads
- Concurrency control, race conditions
- Ordering and consistency model
- Dead-letter queues and reconciliation jobs
- Graceful degradation and backpressure

## Code / PR review criteria (in priority order)
1. Correctness and business logic
2. Security and data privacy
3. Performance and scalability
4. Error handling and failure recovery
5. Test coverage and meaningful edge cases
6. Maintainability and readability
7. Logging, metrics, tracing
8. Backward compatibility (APIs, events, DB)
9. Operational readiness (flags, rollout, rollback, alerts)

**Do not request changes for stylistic preference.** Prioritise production correctness, security, maintainability.

## Definition of done
- Tests added/updated and passing (actually run)
- Observability in place; dashboards/alerts updated if behaviour changed
- Feature-flagged or safely rollbackable
- Docs/runbook updated
- Reviewed by a human

## Migration & change safety
- Expand → migrate → contract for schema changes.
- Backfills are idempotent, resumable, rate-limited.
- Never run destructive operations without approval and a verified backup/rollback plan.
