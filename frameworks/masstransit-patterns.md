# MassTransit patterns in .NET

Load when: MassTransit, sagas MassTransit, MassTransit testing, endpoints, outbox MassTransit, RabbitMQ Service Bus configuration.

## Rule

MassTransit buys you bus abstractions, endpoints, retries, sagas, and
test harnesses over RabbitMQ/Service Bus/Kafka. The patterns in the
other guides still apply underneath: the library moves the plumbing,
not the delivery semantics or idempotency duties.

## Shapes that matter

- **Consumers as endpoints**: `IConsumer<T>` handlers registered per
  endpoint with explicit concurrency/prefetch configuration. Endpoint
  naming and queue topology are deployment contracts; renaming queues
  orphans in-flight work.
- **Outbox**: MassTransit's outbox middleware wraps the publish in the
  EF Core transaction when configured (`UseEntityFrameworkOutbox`):
  the same atomicity deal as `../producers/transactional-outbox-relay.md`,
  with the library owning relay mechanics. Verify your transport +
  EF version combination supports the transactional publish mode you
  assume.
- **Sagas**: MassTransit saga state machines persist saga instances
  (EF/Mongo/in-memory stores in tests) with correlation ids. The
  store is production state: its migrations, retention, and stuck-saga
  queries are operational work, not test scaffolding.
- **Retries/DLQ**: MassTransit retry policies (immediate/X
  delayed/redelivery) and error queues map to
  `../reliability/retries-dead-letter-and-poison.md`; configure attempts
  and redelivery deliberately per endpoint, route error queues
  somewhere monitored.
- **Testing harness**: `MassTransit.Testing` harness runs the bus
  in-process with consumable published/sent message assertions,
  enabling saga/consumer tests without a broker (see
  `../testing/messaging-testing.md`).

## Boundaries

Framework magic hides transport specifics that bite in production:
RabbitMQ publisher confirms, Service Bus sessions, Kafka partitioning
all behave differently under the same MassTransit API. Read the
transport-specific docs for the guarantees you rely on, and test
against the real transport in integration suites.

## Check before merging

- Endpoint/queue names treated as deployment contracts.
- Outbox mode verified against the actual transport/store combo.
- Saga persistence store migrated, retained, and queryable for stuck instances.
- Retry/DLQ policies configured per endpoint with monitored error queues.
