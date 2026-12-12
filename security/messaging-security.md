# Messaging security

Load when: messaging security, broker TLS, mTLS messaging, topic ACLs, message signing, tenant isolation topics, broker credentials.

## Rule

Brokers are trust boundaries with storage attached. Authenticate
producers and consumers, encrypt in transit (and at rest where the
broker supports it), scope topics/queues per tenant and purpose, and
treat payloads as untrusted until schema and signature say otherwise.

## Transport and access

- TLS everywhere between clients and brokers; mTLS where service
  identity matters (partner feeds, high-value topics). Broker admin
  interfaces and management APIs are never internet-facing; they are
  crown-jewel surfaces behind network policy and strong auth.
- Per-service credentials with least privilege: a producer for
  `orders.created` cannot publish to `payments.*` or consume other
  services' queues. Topic/queue ACLs are reviewed like IAM policies,
  because they are.
- **Tenant isolation**: tenant-scoped topics/queues or tenant-prefixed
  addressing with broker-side authorization, not just a tenant field
  in the payload that every consumer must remember to check. Shared
  topics with payload-level tenancy need the consumer-side check
  tested like object-level authorization (dotnet-security pack).

## Payload integrity

- Schema validation at consumption (registry/contract checks) bounds
  malformed and hostile payloads before handlers run.
- Where producers/consumers cross trust boundaries, sign messages
  (detached signatures or authenticated encryption with managed keys)
  and verify on consume; a queue readable by many principals is not
  an integrity proof.
- Secrets/PII in payloads: minimize, encrypt field-level where
  retention demands, and assume broker retention + DLQs + backups are
  in the data inventory for privacy purposes.

## Boundaries

Broker ACLs do not replace application authorization: a properly
authenticated producer can still send semantically unauthorized
commands (other tenant's aggregate ids). Application checks stay
inside handlers (see `../consumers/consuming-and-scaling.md`).

## Check before merging

- TLS/mTLS and per-service credentials on every broker connection.
- Topic/queue ACLs least-privilege per producer/consumer pair.
- Tenant isolation enforced by addressing/ACLs plus handler checks.
- Payloads crossing trust boundaries are schema-validated and, where
  required, signed/encrypted with managed keys.
