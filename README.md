# dotnet-messaging

A Savo skill pack for messaging done properly in .NET systems. It is a
set of small, single-topic guides an LLM loads on demand through Savo,
so only the context a task actually needs enters the conversation:
broker selection, contract/versioning discipline, at-least-once
delivery with idempotent handlers, retries and dead letters, the
transactional outbox, consumer scaling, ordering and partitioning,
sagas, MassTransit patterns, broker security, observability, testing,
retention/replay operations, and delayed delivery.

This pack runs at two moments that matter. At **initial design and
planning**, because delivery guarantees, ordering needs, contract
evolution, and retention are decisions that are cheap before producers
and consumers depend on them. And again at **review**
(quality-control and final-review stages), where ack/idempotency
handling, DLQ policy, ordering assumptions, and lag visibility are
audited against the guides. Messaging that is only reviewed for
"messages flow" drifts into silent loss and silent duplication.

## Install and use

```bash
savo install github:SavoCLI/dotnet-messaging
savo install github:SavoCLI/dotnet-messaging -g   # global
savo get-skills messaging
savo read dotnet-messaging reliability/at-least-once-and-idempotency.md
savo stage review                                # load at review time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then let
it route by tag and load guides as topics come up. The guides are
small on purpose: each states a rule, the mechanism that makes the
naive approach lose or duplicate work, the shape to use instead, where
it stops applying, and the checks to run before merging.

## Categories

| Category | Guides |
| --- | --- |
| `fundamentals/` | Choosing brokers by semantics: queues, topics, streams |
| `contracts/` | Message contracts and versioning, schema-registry compatibility modes |
| `reliability/` | At-least-once + idempotency, retries/DLQ/poison handling |
| `producers/` | Transactional outbox relay (polling and CDC), publish-after-commit |
| `consumers/` | Competing consumers, prefetch/flow control, scaling by partition |
| `ordering/` | Per-key/per-partition guarantees, sequence checks, hot partitions |
| `sagas/` | Orchestration vs choreography, compensations, timeouts, stuck-saga detection |
| `frameworks/` | MassTransit endpoints, outbox, sagas, and test harness |
| `security/` | Broker TLS/mTLS, topic ACLs, tenant isolation, signed payloads |
| `observability/` | Correlation propagation, lag-by-age, outbox age, DLQ alerts |
| `testing/` | Broker integration tests, duplicate/poison/schema cases |
| `operations/` | Retention/compaction, erasure in logs, rehearsed replay |
| `scheduling/` | Delayed/scheduled delivery semantics and cancellation |
| `brokers/` | Kafka groups/rebalancing/idempotent producers, RabbitMQ confirms/quorum queues, Service Bus sessions/settlements |
| `reliability/` (transport DLQ) | Per-transport dead-letter mechanics and replay paths (see reliability category) |

## Stance

Messaging is distributed systems with storage attached. Design for
duplicates, replays, and partial failure by default; make handlers
idempotent, acks follow commits, dead letters inspectable, and
contracts evolve additively. "Exactly once" claims are scoped to a
named boundary or they are marketing. The transactional outbox (see
also the dotnet-data pack) is the default bridge from relational
writes to brokers.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.
