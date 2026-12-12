# Kafka consumers and producers in practice

Load when: Kafka consumer groups, rebalancing, offset commits, idempotent producer, Kafka transactions, max in-flight requests, at-least-once Kafka.

## Rule

Kafka moves ordering and replay into offsets and partitions. Consumer
group rebalances, offset commits, and producer idempotence settings
decide whether your pipeline duplicates, reorders, or loses work, so
configure them as semantics, not folklore defaults.

## Consumer groups and rebalancing

- A consumer group distributes partitions among its members; joins and
  leaves trigger rebalances where partitions are revoked and reassigned.
  Long processing during rebalance causes repeated revocations: keep
  `max.poll.interval.ms` comfortably above worst-case batch processing,
  poll/commit frequently on long batches, and handle
  `RebalanceInProgress`/`UnknownMemberId` as retryable, not fatal.
- Cooperative rebalancing (`group.protocol=cooperative-sticky` in newer
  clients) revokes only partitions being moved, avoiding stop-the-world
  pauses as membership changes. Fewer, longer-lived consumers beat
  churny ones; investigate rebalance storms as a symptom (slow
  processing, session timeouts, deploy churn).
- Static group membership (`group.instance.id`) avoids rebalances across
  planned restarts of a known instance set.

## Offsets and processing

- Auto-commit is a duplicate/loss dial: committing before processing
  loses on crash; committing after processing (manual offset, batched
  with the business commit where possible) redelivers on crash and
  demands idempotent handlers (see
  `../reliability/at-least-once-and-idempotency.md`).
- `enable.auto.commit=false` plus commit-after-effect is the default
  posture for side-effecting consumers. Exactly-once processing
  pipelines transactionally tie offset commits to output writes
  (read_committed + transactional producer) only within Kafka's
  boundary.
- Session and poll timeouts are sizing decisions: slow handlers need
  longer intervals or smaller batches, not disabled liveness checks.

## Producer settings

- **Idempotent producer** (`enable.idempotence=true`, the modern
  default in current clients) prevents duplicate records on retry for
  the producer session: requires `acks=all` and bounded in-flight
  requests. It prevents duplicates from retried batches, not from
  application-level re-sends.
- **Transactional producer** extends atomicity to multiple partitions
  plus consumer offsets (read-process-write pipelines). It carries
  fencing/timeout machinery and operational cost; use it inside its
  boundary, never as an app-wide default gesture.
- Ordering per partition is destroyed by retries with multiple
  in-flight batches unless idempotence preserves order; keep
  `max.in.flight.requests.per.connection` at 1 unless idempotence/
  transactional settings make higher values order-safe.

## Boundaries

Kafka guarantees are per-partition (see
`../ordering/partitioning-and-ordering.md`). Client library defaults
vary by language/version; verify effective configs in production code
paths, not tutorial snippets.

## Check before merging

- Offset commits happen after effects; auto-commit off for side effects.
- Rebalance behaviour tested (scale members up/down during processing).
- Idempotence/acks/in-flight configured as a coherent set.
- Consumer timeouts sized vs worst-case batch processing.
