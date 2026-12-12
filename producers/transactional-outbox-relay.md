# Transactional outbox relay

Load when: transactional outbox, outbox relay, polling publisher, CDC publishing, dual write, event publication atomicity.

## Rule

The domain write and the outbox row commit together; a separate relay
publishes from the outbox. Publishing mark-then-send or send-then-save
both lose or duplicate events on the crash you did not rehearse.

## Relay mechanics

- **Polling relay**: workers claim unpublished rows in batches
  (`SELECT ... FOR UPDATE SKIP LOCKED` or provider equivalents),
  publish in commit/id order per aggregate, then mark dispatched or
  delete in the same claiming transaction pattern. Claim leases and
  visibility timeouts must exceed worst-case publish time, or two
  relays publish the same row (consumers dedupe; see
  `../reliability/at-least-once-and-idempotency.md`).
- **CDC relay** (Debezium-style log tailing): reads commit log changes
  with exactly the database's ordering, at infrastructure cost
  (replication slots, retention management). Powerful where available,
  another moving part to operate.
- **Mark dispatched only after broker accept** (publisher confirms /
  transactional producer where supported). Marking on send attempt
  loses the publish-on-crash window the outbox exists to close.

## Ordering and throughput

- Per-aggregate order is preserved by publishing in outbox order and
  partitioning by aggregate id downstream; global order across
  aggregates is neither promised nor usually needed.
- Batch size vs latency: small batches publish sooner and cost more
  transactions; tune from lag metrics (oldest unpublished row age),
  which is the relay's headline SLO.
- Dispatched rows are deleted/archived on a schedule; the outbox table
  is a queue, not a history archive (history lives in the event log or
  audit store if you need it).

## Boundaries

The outbox solves atomicity of (state, intention-to-publish). It does
not make downstream effects atomic; that is the consumer's inbox and
idempotency job. For same-database subscribers, shared transactions
may make the pattern unnecessary ceremony.

## Check before merging

- Crash tests: kill between commit and publish, between publish and
  mark; assert no loss and bounded duplicates.
- Relay lag metric (oldest pending age) alerted.
- Claim safety under multiple relay instances tested.
- Dispatched-row cleanup scheduled and monitored.
