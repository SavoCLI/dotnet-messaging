# Testing messaging systems

Load when: messaging tests, broker integration tests, Testcontainers Kafka RabbitMQ, MassTransit testing harness, duplicate delivery tests, schema contract tests.

## Rule

Messaging tests must prove delivery semantics, not just handler logic:
publish through the real serialization, deliver through a real broker
(or faithful harness), and force the ugly cases (duplicates, redelivery,
out-of-order, poison) on purpose.

## Layers

- **Handler unit tests**: pure handler logic against fakes (see the
  dotnet-testing pack). Fast, and blind to envelope/ack/serialization
  behaviour by design.
- **Harness tests** (MassTransit.Testing, in-memory transports):
  endpoint wiring, saga transitions, retry/DLQ policy configuration
  asserted without a broker. Great for flow logic, silent about real
  broker semantics.
- **Broker integration tests**: Testcontainers-backed RabbitMQ/Kafka/
  Service Bus emulator where the platform allows, publish->consume
  round trips through production serialization and ack settings,
  consumer-lag and redelivery behaviour observed directly.

## Cases that must exist

- Duplicate delivery: same message twice, handler effect once
  (idempotency proof from `../reliability/at-least-once-and-idempotency.md`).
- Crash between effect and ack: redelivery replays safely.
- Poison message: handler throws deterministically, queue keeps
  flowing, DLQ receives it after policy attempts.
- Schema evolution: old-format payload consumed by new handler and
  vice versa (see `../contracts/message-contracts-and-versioning.md`).
- Out-of-order/parallel delivery for partitioned topics where order
  matters (see `../ordering/partitioning-and-ordering.md`).

## Fixture discipline

- Unique queues/topics/vhosts per test class, drained between tests;
  consumers from a previous test still attached are cross-talk flakes.
- Wait on observable state (consumed a message, DLQ depth, sagas
  progressed) with timeouts, never sleeps (dotnet-testing pack).
- Container readiness waits per the testing pack's Testcontainers
  guide; broker admin readiness is its own check.

## Boundaries

In-memory transports in unit suites do not prove broker ACLs, TLS, or
persistence settings. Integration tiers cover those once per
configuration, not per handler.

## Check before merging

- Duplicate/redelivery and poison cases are automated tests.
- Schema compatibility asserted in CI (registry or golden payloads).
- Fixtures isolate queues/topics and dispose consumers reliably.
- Real-broker smoke exists for transport-specific settings.
