# Broker retention, compaction and replay operations

Load when: retention, Kafka compaction replay, message expiry, DLQ retention, broker storage, replaying messages, topic lifecycle.

## Rule

Retention is a data policy with privacy and disk consequences, and
replay is an operational procedure, not a consumer-group shrug. Set
retention per topic/queue deliberately, and rehearse replay before
you need it during an incident.

## Retention design

- **Queues/tasks**: messages live until acked (+ DLQ retention). DLQ
  retention is a triage window (days), after which payloads expire by
  policy; unbounded DLQs are leaks.
- **Streams/logs**: time- and size-based retention per topic from
  consumer lag tolerance and replay needs. Consumer groups whose
  offsets fall behind retention lose messages silently (Kafka) or must
  be monitored as a lapsed-subscription incident.
- **Compaction** (Kafka log compaction): keeps latest value per key,
  ideal for state-change feeds and changelog topics. Compaction is
  not deletion: tombstones, key design, and privacy erasure (compaction
  eventually drops old values, on the broker's schedule) all need
  explicit thought for erasure requests.
- Privacy erasure in retained logs is a designed procedure (tombstone
  + compaction wait, or topic rebuild), not an `UPDATE`. Legal holds
  extend retention deliberately.

## Replay operations

- Replay from a point (offset/timestamp/DLQ) into the same consumers
  requires idempotent handlers and usually a dry-run environment or
  shadow consumer group first.
- Rebuilding projections from logs: consumers must handle duplicates
  and out-of-order during rebuild catch-up (see
  `../ordering/partitioning-and-ordering.md`), and downstream effects
  (emails, payments) must be suppressed or deduped during replay.
- Backpressure during replay: replay storms have taken down producers'
  neighbours; throttle replay rates like any load test.

## Boundaries

Retention settings are per-topic, per-environment. A staging topic
retaining 30 days teaches habits production (7 days, compliance-held)
will punish. Document retention rationale where the topic is created,
not in a wiki that dies with its author.

## Check before merging

- Retention (time/size), DLQ retention, and erasure path stated per topic.
- Consumer lag alerts account for retention expiry risk.
- Replay procedure written, idempotency-verified, throttled.
- Compaction key/tombstone design reviewed where used.
