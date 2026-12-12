# RabbitMQ publisher confirms and quorum queues

Load when: RabbitMQ confirms, publisher confirms, quorum queues, consumer acknowledgements, RabbitMQ replication, lazy queues.

## Rule

RabbitMQ's default queue is fast and single-node precious. For data
you cannot lose, use quorum queues (replicated, quorum-acknowledged)
and publisher confirms, and ack only after your effect commits.

## Publisher confirms

- Without confirms, a publish that reaches a dead connection can vanish
  silently. Channel-level publisher confirms (`ConfirmSelect` in the
  .NET client, `publisherConfirmType` in MassTransit setups) turn
  routing into an ack/nack you must await and correlate.
- Confirms prove the broker accepted responsibility (persisted/routed
  per queue type), not that consumers processed: combine with the
  outbox pattern for end-to-end atomicity.
- Returned messages (unroutable) are a separate signal from nacks;
  handle both or mandatory-flag losses stay invisible.

## Quorum queues

- Quorum queues replicate messages across nodes with quorum agreement
  before accepting writes, surviving node loss without data loss, at
  higher latency than mirrored-classic approximations they replaced.
- Delivery-limit and poison handling is built in: redeliveries beyond
  the limit dead-letter automatically, which pairs with
  `../reliability/retries-dead-letter-and-poison.md`.
- Lazy queues (memory pressure relief) and stream queues (retained
  log semantics) are different queue types with different tradeoffs;
  choose per workload instead of defaulting every queue the same.

## Consumer acks bound to transactions

- Manual ack after the business transaction commits; nack/reject with
  `requeue` only where requeue order and duplicate handling are
  understood (requeue returns to head and can hot-loop a poison
  message before delivery limits engage on quorum queues).
- Prefetch (`BasicQos`) bounds in-flight unacked work per consumer;
  size it with processing time and downstream capacity (see
  `../consumers/consuming-and-scaling.md`).

## Boundaries

Quorum replication protects against node loss, not logical corruption
or bad publishes, which replicate faithfully. Federation/shovel
topologies are operations features with loop and ordering hazards;
model them explicitly when used.

## Check before merging

- Publisher confirms enabled and awaited; unroutable returns handled.
- Durable data lives on quorum queues (or justified alternatives).
- Consumer acks follow commits; requeue policy is deliberate.
- Poison delivery limits and DLQ routing configured per queue.
