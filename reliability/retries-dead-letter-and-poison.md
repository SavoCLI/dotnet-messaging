# Retries, dead letters and poison messages

Load when: retries, dead letter queue, poison messages, backoff, redelivery limits, DLQ triage, replay.

## Rule

Retries handle transient failure; dead-letter queues handle permanent
failure; poison messages are the ones that will never succeed and must
not block the line forever. Bound every retry, make every dead letter
inspectable, and give replay an operator path.

## Retry policy shape

- Exponential backoff with jitter, attempt caps per message, and
  escalating visibility over in-place hot loops. Immediate tight-loop
  retries convert brief blips into self-inflicted outages.
- Distinguish transient (downstream 503, timeout) from permanent
  (schema violation, deleted tenant, validation failure) at the handler
  boundary: permanent failures skip retries straight to DLQ with the
  error recorded, transient ones retry then DLQ.
- Retry budgets are per-queue/per-consumer signals: alert when retry
  rates climb, because retries amplify load exactly when the system
  is least able to absorb it.

## Dead letters as a product

- DLQ entries carry the original payload (subject to retention/privacy
  rules), failure reason/attempt history, and correlation ids, so a
  human or tool can inspect, fix, and replay.
- Replay is an explicit operation: fix the handler or the data, replay
  selected messages through the normal handler path (idempotency
  required, see `at-least-once-and-idempotency.md`), audit the replay.
  Editing payloads in DLQ tooling without an audit trail is how
  phantom effects are born.
- Retention on DLQs is finite by design; unbounded DLQs become
  unnoticed data graveyards and privacy liabilities.

## Poison specifics

A message that crashes the handler deterministically (deserialization
crashes, pathological payloads) must be quarantined after N attempts
by policy, never redelivered infinitely ahead of healthy messages.
Per-message attempt counting must survive consumer restarts (broker
redelivery counts or your own attempt store), not reset per process.

## Boundaries

Broker-native retry/DLQ features vary (RabbitMQ quorum queues, Service
Bus delivery count + DLQ, Kafka manual offset + DLQ topics). Use the
native mechanics where they exist instead of hand-rolling parallel
plumbing, but keep the policy (caps, backoff, replay) uniform across
queues.

## Check before merging

- Retry caps, backoff, and permanent-vs-transient classification defined.
- DLQ payloads preserve diagnostics without leaking secrets/PII raw.
- Replay path is documented, audited, and idempotency-safe.
- Poison-message behaviour tested (crashing handler, queue keeps flowing).
