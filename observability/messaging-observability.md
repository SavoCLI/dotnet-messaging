# Messaging observability

Load when: messaging observability, consumer lag, tracing across async boundaries, correlation ids, outbox lag, broker metrics.

## Rule

Async flows are where observability goes to die unless correlation is
designed in: propagate trace/context ids in message headers, measure
lag per consumer (age, not just count), and alert on the queues that
matter before users notice.

## Signals

- **Correlation/causation ids** in headers on every publish (W3C
  trace-context propagation into headers where the stack supports it,
  custom correlation ids where it does not). Saga/process ids ride
  along. A handler log line without the message's correlation id is
  archaeology.
- **Lag as age**: oldest unprocessed message timestamp per consumer/
  partition, not just queue depth. Depth lies under variable message
  sizes and priorities; age maps to user-visible staleness.
- **Outbox age**: oldest unpublished outbox row is the relay SLO
  (see `../producers/transactional-outbox-relay.md`); alert on age
  thresholds tied to downstream expectations.
- **Rates and failures**: publish/consume rates per topic, handler
  error/DLQ rates, redelivery counts. A DLQ filling is an alert, not a
  dashboard curiosity.
- **Broker/platform metrics**: connections, unacked messages, disk/
  retention pressure, partition leader health (Kafka), for those who
  operate the broker (see `../operations/broker-retention-and-replay.md`).

## Payload logging discipline

Log metadata (ids, type, size, outcome), not payload bodies, by
default: payloads carry PII/secrets and are neither lawful nor useful
to spray into logs. Debug payload capture is a scoped, expiring,
redacted operation.

## Boundaries

Tracing across async boundaries only works if every hop forwards
context: HTTP → outbox → relay → broker → consumer → downstream HTTP.
A hop that drops headers breaks the chain silently; test propagation
end to end, including through frameworks (MassTransit, NServiceBus,
Kafka clients all have context-propagation behaviours to verify).

## Check before merging

- Correlation/causation ids propagate producer → broker → consumer →
  downstream in integration tests.
- Lag-by-age and DLQ-rate alerts exist per critical consumer.
- Payload logging is metadata-only; bodies redacted/expired if captured.
- Dashboards answer "which consumer is behind, since when, on what".
