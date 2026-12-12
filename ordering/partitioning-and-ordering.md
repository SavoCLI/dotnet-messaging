# Partitioning and ordering guarantees

Load when: ordering, partitions, per-key ordering, out-of-order events, sequence numbers, Kafka partitioning, hot keys.

## Rule

Ordering is per partition/key, never global by default, and consumers
that need sequence must enforce it themselves. Design partition keys
for order where needed and load spread everywhere, then decide how
consumers handle gaps.

## Guarantees, stated precisely

- **Per-key order**: messages for one aggregate/key arrive in publish
  order within their partition. This is the guarantee most systems
  actually need (each order's events in sequence).
- **Per-partition order**: everything in one partition is ordered,
  including unrelated keys that hash there; useful and coarser.
- **Global order**: essentially never available at scale. Designs
  assuming it (consumer applies events and sees causal order across
  aggregates) need sequence/version checks in the handlers.
- Retries, DLQ replays, and multi-instance relays break naive order
  assumptions: a redelivered older message arrives after newer ones.

## Designing for gaps

- Carry per-aggregate sequence numbers or aggregate versions in
  events; consumers buffer or reject out-of-order arrivals per their
  consistency needs (apply-if-next, else park/retry).
- Version-stamped state transitions (optimistic concurrency on the read
  model) make stale events harmless: apply only if event version >
  current version.
- Tombstones/deletes are events too; ordering bugs often surface as
  resurrected records when deletes arrive before creates.

## Partition key choice

- Key by the aggregate/entity id whose order matters; salt only where
  a single key's volume exceeds one partition's throughput and relaxed
  per-key order is acceptable.
- Cardinality: too few partitions cap parallelism forever (partitions
  are hard to split); too many hurt rebalance and retention economics.
  Choose headroom at topic creation, the cheap moment.

## Boundaries

Ordering guarantees are per broker/partition configuration, not per
topic name. Verify the actual guarantee (producer acks, partitioner
behaviour, consumer isolation levels) in docs/tests instead of
assuming topic-level order from a tutorial.

## Check before merging

- Order requirements stated per stream (per-key, per-partition, none).
- Consumers tolerant of redelivery/replay reordering, with version checks.
- Partition count and key cardinality sized with headroom and skew analysis.
- Hot-key behaviour tested or monitored.
