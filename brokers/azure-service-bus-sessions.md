# Azure Service Bus sessions and settlements

Load when: Azure Service Bus sessions, peek lock, abandon defer deadletter, lock renewal, partitioned queues topics, Service Bus ordering.

## Rule

Service Bus sessions give per-session ordering and stateful receivers
at the cost of session-lock management. Use sessions only where
entity-ordered processing is a requirement, and settle messages
(complete/abandon/defer/dead-letter) as explicit decisions.

## Sessions mechanics

- Sessionful entities (`RequiresSession = true`) deliver messages from
  one session to one receiver at a time, preserving order per session
  id (your aggregate/tenant key). The receiver holds a session lock
  with a timeout that must be renewed during long processing, or the
  session is handed to another receiver mid-work.
- Session distribution is not load-balanced by message count: hot
  sessions serialize everything. Monitor per-session lag and lock-loss
  rates; a single hot session may need key salting or a different
  ordering granularity (see `../ordering/partitioning-and-ordering.md`).
- Non-session queues/topics process competitively without order
  guarantees beyond arrival; do not mix assumptions across entity types
  silently.

## Settlement decisions

- **Complete** after the effect commits (peek-lock default settlement):
  crash before complete redelivers, handlers stay idempotent
  (`../reliability/at-least-once-and-idempotency.md`).
- **Abandon** releases back to the queue promptly, appropriate for
  transient failures where immediate retry is desired; delivery-count
  increments toward the DLQ threshold.
- **Defer** parks the message invisibly until a later `ReceiveDeferred`
  by sequence number: the scheduling/revisit mechanism, with state
  that must survive receivers (see `../scheduling/delayed-and-scheduled-delivery.md`).
- **Dead-letter** with reason/description, reviewed and replayed via
  subqueue receives; exceeding `MaxDeliveryCount` dead-letters
  automatically, so poison policy is partly broker-configured.

## Lock renewal

Long processing inside a session/peek-lock must renew locks
(`RenewMessageLockAsync` / auto-renew in client options) or the lock
expires, another receiver gets the message, and your first handler's
commit becomes a duplicate. Renewal loops need cancellation and
failure handling: a failed renewal means stop and let redelivery happen,
not push on blindly.

## Boundaries

Partitioned Service Bus entities change ordering/transaction scopes;
know whether yours is partitioned before promising per-entity order
across partitions.

## Check before merging

- Session use justified by ordering need; session key design reviewed.
- Lock renewal wired for long handlers with expiry handling tested.
- Settlement choices (complete/abandon/defer/dead-letter) explicit per path.
- DLQ subqueues monitored with replay procedure.
