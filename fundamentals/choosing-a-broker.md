# Choosing a broker or queue

Load when: choosing a broker, RabbitMQ vs Kafka vs Service Bus vs NATS, queues vs topics vs streams, service bus selection.

## Rule

Pick the transport by its delivery and ordering semantics, not by logo.
Queues compete work to consumers, topics fan out copies, and log/stream
platforms retain ordered history for replay. Those are different
products wearing the word "messaging".

## Shapes

- **Work queues / topics (RabbitMQ, Azure Service Bus, SQS/SNS, NATS JetStream basics)**: producers publish messages consumed by competing worker pools or subscribed services. Choose for command distribution, job offloading, and fan-out notifications where retention is short and consumption is the point.
- **Log/stream platforms (Kafka, Redpanda, Pulsar)**: partitioned, retained, replayable append-only logs. Choose for event streaming, stream processing, and audit-grade history where consumers keep offsets and replay is a feature.
- **In-process channels**: same-app producer/consumer decoupling with zero durability guarantees (see the dotnet-http/runtime background-jobs pattern). Correct until restart must not lose work.
- **Database outbox polling**: messages as rows in your existing store, relayed by your own workers (see `../producers/transactional-outbox-relay.md`). No new infrastructure, ordering and throughput are yours to engineer.

## Selection questions

- Must messages survive broker and producer restarts? (durability, replication, persistence)
- Is order per key, per partition, or irrelevant? (see `../ordering/partitioning-and-ordering.md`)
- Is replay required (rebuild projections, reprocess after a bug fix)? Retention and offset semantics decide this, not hope.
- Who consumes: your services only, or third parties on documented contracts? (see `../contracts/message-contracts-and-versioning.md`)
- Operating model: managed cloud service vs self-hosted cluster, and who pages whom at 03:00?

## Boundaries

Do not adopt a stream platform to implement a job queue, or a queue to
implement an event log. Both mistakes surface as retention surprises:
consumers re-reading history they should not see, or queues growing
until nobody can tell what is pending versus historical.

## Check before merging

- Delivery, ordering, retention, and replay requirements stated before product choice.
- Durability/erasure obligations (GDPR deletes in retained logs) considered.
- Operational owner named for the broker in production.
- Escape hatch assessed: consumers behind an internal messaging abstraction, not broker SDK calls in domain code.
