# Delayed and scheduled delivery

Load when: delayed messages, scheduled delivery, timers in sagas, delayed retries, cron messaging, visibility timeouts.

## Rule

Delayed delivery is a broker/scheduler feature with its own precision
and durability semantics. Never implement delays with sleeps in
handlers or in-memory timers for work that must survive restarts;
schedule it where the platform guarantees it, and design the
at-least-once arrival accordingly.

## Mechanisms

- **Broker-native delay/visibility**: Service Bus scheduled messages,
  RabbitMQ delayed-exchange plugins or TTL+DLX dead-letter loops,
  Kafka has no native delay (use a scheduling topic/consumer that
  re-publishes when due, or an external scheduler).
- **Database scheduling**: rows with `due_at` claimed by workers
  (`SKIP LOCKED` polling) double as the outbox pattern and survive
  restarts with full auditability. Precision is your poll interval.
- **Saga timeouts** (MassTransit/NServiceBus scheduling): timeout
  messages persisted by the framework/scheduler store; verify their
  durability story before trusting multi-day timeouts to an in-memory
  scheduler in production.

## Semantics to state

- **Precision**: delays are usually best-effort (seconds accuracy is
  typical, not milliseconds). Ordering among messages scheduled for
  the same instant is not meaningful.
- **Late is normal**: consumer lag adds to nominal delay; contracts
  phrased as "no earlier than" are safe, "exactly at" are not.
- **Cancellation**: scheduled work needs a cancel path (delete token,
  tombstone check at delivery, saga state check) because "we changed
  our mind" arrives after scheduling. Handlers verify current state
  before acting, as with retries.
- **Clock and timezone**: schedule in UTC instants; local-time
  recurring schedules (9am Berlin) are a timezone/DST design, stored
  as wall-clock-plus-zone intent, not converted once at schedule time.

## Boundaries

Short in-process delays for retry backoff inside a handler are fine;
anything user-visible or restart-surviving belongs in broker/DB
scheduling. Do not build cron with `while(true) { Sleep; }` loops in
web processes.

## Check before merging

- Delay mechanism and its precision/durability stated per use case.
- Cancellation/supersession path tested (schedule, cancel, no effect).
- Handlers tolerate late and duplicate arrivals idempotently.
- Recurring local-time schedules handle DST explicitly.
