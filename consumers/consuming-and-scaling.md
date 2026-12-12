# Consuming and scaling consumers

Load when: scaling consumers, competing consumers, prefetch, concurrency limits, consumer lag, hot partitions, backpressure in messaging.

## Rule

Consumers scale by partition/queue parallelism, not by threads inside
one consumer ignoring ordering. Prefetch and concurrency are flow
control dials: too much parallelism destroys ordering and downstream
capacity; too little is lag.

## Semantics first

- **Competing consumers** on a queue share work: any instance may get
  any message, so handlers must be order-independent and idempotent
  (see `../reliability/at-least-once-and-idempotency.md`).
- **Partitioned streams** (Kafka, Service Bus topics with partitions):
  parallelism is bounded by partition count, and per-key order holds
  within a partition. Scaling analysis starts at partition count and
  key distribution, not instance count.
- **Ordering vs parallelism is a trade you declare**: per-aggregate
  sequential processing with N parallel partitions beats global
  sequential processing by orders of magnitude; design keys (aggregate
  id) to spread load without hot keys.

## Flow control

- Prefetch/inflight limits (RabbitMQ prefetch, Kafka `max.poll.records`)
  bound how much unacked work one consumer holds. Oversized prefetch
  hoards messages on a dying consumer; undersized starves throughput.
- Consumer concurrency per instance × instances × prefetch must stay
  within downstream capacity (database connections, downstream rate
  limits). The limiter is usually the database, discovered via lag.
- Backpressure signals (lag growth, retry storms) should shed or scale
  deliberately: autoscale on lag/age, never on CPU alone for IO-bound
  consumers.

## Boundaries

Scaling consumers does not fix a handler that is slow per message;
profile the handler (the dotnet-performance pack applies) before
adding instances that multiply the same inefficiency.

## Check before merging

- Parallelism unit (partition/key) and order guarantees stated per queue.
- Prefetch/concurrency sized against downstream capacity, with lag alerts.
- Hot-key analysis for partition keys under production skew.
- Scale test shows lag drains when instances/partition counts change.
