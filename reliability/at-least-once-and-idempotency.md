# At-least-once delivery and idempotent handlers

Load when: at least once, exactly once, idempotent consumer, duplicate messages, dedupe, acknowledgements, redelivery.

## Rule

End-to-end exactly-once delivery across a network and a database does
not exist. Design for at-least-once (or at-most-once where loss is
acceptable) and make handlers idempotent so duplicates are harmless.
The acknowledgement boundary decides what gets redelivered.

## Acknowledgement discipline

- Ack **after** the effect commits, never before. Ack-then-process
  loses work on every crash in between; process-then-ack redelivers on
  crash, which idempotency absorbs.
- Manual ack modes (vs auto-ack) are the default for anything with
  side effects. Understand what your client library acks on exception
  vs on handler completion.
- Visibility/ack timeouts longer than worst-case processing, or the
  broker redelivers work still in flight and you get duplicate
  concurrent execution, not just sequential duplicates.

## Idempotency mechanics

- Every message carries a stable id (producer-generated, surviving
  retries and outbox republication). Consumers record processed ids in
  an inbox table **in the same transaction** as the business effect:
  duplicate delivery finds the id, skips the effect, acks.
- Effects themselves can be made naturally idempotent (upserts by
  natural key, state transitions guarded by current state) as a second
  line of defense; dedupe windows and retention must cover the maximum
  redelivery horizon, including DLQ replays.
- Outbound calls from handlers (emails, payments, downstream publishes)
  need the same treatment: either dedupe keys sent downstream, or
  accept that the handler's transaction cannot cover the outside world
  and design compensation/reconciliation.

## Boundaries

"Exactly-once" product claims usually mean exactly-once processing
within one system boundary (transactional producer/consumer pairs in
Kafka Streams style systems). The moment an effect leaves that boundary
(a database write here, an HTTP call there), you are back to dedupe
and reconciliation. Name the boundary in designs.

## Check before merging

- Handler effects are idempotent or deduped by message id in-transaction.
- Acks happen post-commit; visibility timeout > worst-case processing.
- Dedupe retention covers redelivery plus DLQ replay horizons.
- Duplicate-delivery tests exist (force redelivery, assert one effect).
