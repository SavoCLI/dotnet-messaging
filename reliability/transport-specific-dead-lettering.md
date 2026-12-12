# Dead-lettering across transports

Load when: dead letter queue comparison, RabbitMQ DLX, Kafka DLQ topics, Service Bus dead letter subqueue, NATS JetStream advisories, poison handling per broker.

## Rule

Every broker dead-letters differently: what metadata survives, whether
order is preserved on replay, and how attempts are counted. Design
triage and replay per transport instead of assuming a generic DLQ.

## RabbitMQ

- Dead-letter exchanges route nacked/expired/max-length messages to a
  DLQ with `x-death` headers recording reason, queue, time, and
  redelivery history. Quorum queues add automatic delivery limits
  (poison quarantine) with per-queue max deliveries.
- Requeueing from DLQ back to the original exchange restarts the
  cycle; replay usually means publishing fresh messages (new ids or
  dedupe-aware) to the main exchange after fixing the cause.

## Kafka

- No native DLQ: consumers catch failures, publish the record (usually
  with failure metadata headers) to a DLQ topic, then commit the
  original offset. Idempotent/transactional DLQ publishing ties the
  DLQ write to the offset commit where exactly that boundary matters.
- Replay reads the DLQ topic (retained like any topic) and republishes
  to the main topic after fixes; offset resets are consumer-group
  operations with their own hazards for other group members.

## Azure Service Bus

- Dead-letter subqueues per entity with `DeadLetterReason`/
  `DeadLetterErrorDescription`, entered explicitly or automatically at
  `MaxDeliveryCount`. Receivers peek/run from the subqueue to inspect
  and replay; sequence numbers support deferred-message workflows too.
- Abandon increments delivery count; long retry loops age into DLQ
  automatically, so processing-time budgets are part of DLQ policy.

## NATS JetStream

- Streams retain for replay; consumer ack policies (`AckExplicit`,
  `AckNone` for at-most-once) and max-deliver configure redelivery.
  Advisories signal deliveries/failures to monitors; DLQ-equivalent
  handling is a consumer-side publish to a dead-letter stream.
  Verify current client behaviour per version rather than assuming
  Rabbit/Kafka semantics.

## Common discipline

Whatever the transport: attempt counts survive restarts (broker
metadata or your store), DLQ payloads keep diagnostics without raw
secrets, replay is audited and idempotent, and DLQ depth/age alerts
fire before retention quietly deletes the evidence
(see `../operations/broker-retention-and-replay.md`).

## Check before merging

- Transport DLQ mechanics verified in a real-broker integration test.
- Replay path documented per transport (republish vs subqueue receive).
- Attempt counting survives consumer restarts.
- DLQ retention and alerting set before first poison message arrives.
