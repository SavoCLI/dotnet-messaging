# .NET Messaging

Messaging done properly, one small guide at a time. This file is the
router: keep it lean, load the detail only when a topic is in play.

## When this skill runs

At **initial design/planning**, before topics and consumers harden:
delivery guarantees, ordering needs, contract evolution, and retention
are design decisions that are cheap early and painful once producers
and consumers are deployed against them.

And at **review** (`savo stage review` or `savo stage quality-control`),
even if it was not loaded earlier: re-read the guides for the areas that
changed and audit ack/idempotency handling, retry and DLQ policy,
ordering assumptions, and observability. Messaging reviewed only for
"messages flow" drifts into silent loss and duplication. Run it at both.

## Stage discipline

- **Research**: route from the task signals below. Name delivery,
  ordering, retention, and replay requirements before choosing a broker.
- **Confirm**: state contracts and guarantees in the plan: commands vs
  events, evolution rules, idempotency/dedupe design, DLQ/replay story.
- **Execute**: implement producers/outbox and consumers behind the
  internal messaging abstraction; test duplicates and poison on purpose.
- **Quality control / review**: verify ack-after-commit, lag-by-age
  visibility, schema compatibility, and broker security settings.

## Routing table

| When the task mentions | Load |
| --- | --- |
| choosing a broker, RabbitMQ vs Kafka vs Service Bus vs NATS, queues vs topics vs streams | `fundamentals/choosing-a-broker.md` |
| message contracts, event versioning, protobuf vs JSON, additive changes | `contracts/message-contracts-and-versioning.md` |
| schema registry, compatibility modes, Avro, breaking schema changes | `contracts/schema-registry-compatibility.md` |
| at-least-once, exactly-once claims, duplicates, idempotent handlers, dedupe | `reliability/at-least-once-and-idempotency.md` |
| retries, dead letter queues, poison messages, backoff, replay | `reliability/retries-dead-letter-and-poison.md` |
| transactional outbox, dual writes, polling publisher, CDC relay | `producers/transactional-outbox-relay.md` |
| scaling consumers, competing consumers, prefetch, consumer lag, backpressure | `consumers/consuming-and-scaling.md` |
| ordering, partitions, per-key order, out-of-order events, hot keys | `ordering/partitioning-and-ordering.md` |
| sagas, process managers, orchestration vs choreography, compensations | `sagas/long-running-processes-and-sagas.md` |
| MassTransit, endpoints, saga state machines, test harness | `frameworks/masstransit-patterns.md` |
| broker TLS, mTLS, topic ACLs, message signing, tenant isolation | `security/messaging-security.md` |
| correlation ids, tracing across async boundaries, lag metrics, outbox age | `observability/messaging-observability.md` |
| messaging tests, Testcontainers brokers, duplicate/poison tests, contract tests | `testing/messaging-testing.md` |
| retention, compaction, replaying messages, DLQ expiry, topic lifecycle | `operations/broker-retention-and-replay.md` |
| delayed messages, scheduled delivery, saga timeouts, visibility delays | `scheduling/delayed-and-scheduled-delivery.md` |
| Kafka consumer groups, rebalancing, offset commits, idempotent producer, transactions | `brokers/kafka-consumers-and-producers.md` |
| RabbitMQ publisher confirms, quorum queues, consumer acks, delivery limits | `brokers/rabbitmq-confirms-and-quorum-queues.md` |
| Azure Service Bus sessions, peek-lock settlements, defer, lock renewal | `brokers/azure-service-bus-sessions.md` |
| transport-specific DLQ behaviour, replay per broker, poison quarantine | `reliability/transport-specific-dead-lettering.md` |
