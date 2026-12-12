# Message contracts and versioning

Load when: message contracts, event versioning, schema evolution, protobuf vs JSON messages, additive changes, breaking changes, consumer contracts.

## Rule

Messages are contracts with a longer memory than HTTP responses:
retained logs, in-flight queues, and slow consumers mean old and new
shapes coexist. Evolve additively, version deliberately, and never
change the meaning or type of a field that has shipped.

## Commands vs events

- **Commands** tell a specific handler to do something (`PlaceOrder`):
  single consumer intent, may be rejected, belong to the sender's API.
- **Events** declare facts that happened (`OrderPlaced`): broadcast to
  interested consumers, past-tense naming, immutable meaning over time.
- Responses/results are not events. Mixing them produces topics nobody
  can consumer-version safely.

## Evolution rules

- Add new optional fields; never remove, rename, retype, or repurpose
  shipped fields. Defaults must make old readers safe against new
  writers and vice versa (tolerant reader, ignorant writer discipline).
- Enums grow by addition only; unknown enum values must be handled
  (default/unknown member) by consumers, because old consumers will meet
  new values.
- Breaking changes get new topics/queues, new schema subjects, or new
  major versions of the message namespace, with dual-publish/dual-
  consume migration windows. Renaming `orderId` to `id` is breaking.
- Timestamps are instants (`DateTimeOffset` semantics, serialized
  ISO-8601/epoch per format), money is decimal-as-string or minor
  units, ids are strings on the wire. Say it in the contract.

## Formats

- **Protobuf**: compact, typed, schema-first, excellent cross-language
  and stream-log fit. Field numbers are forever (see dotnet-http's
  gRPC guide for the same law).
- **JSON**: debuggable, ubiquitous, payload-bloated; fine for queues
  and low-rate events, wasteful at stream scale.
- **Avro**: schema-registry-native evolution rules; a serious option
  where a registry governs the platform (see
  `schema-registry-compatibility.md`).

## Boundaries

Internal domain events that never leave one bounded context can evolve
faster, but retained history still outlives deploys. If a consumer in
another service exists, it is a contract however informal the team feels.

## Check before merging

- Schema diff reviewed for additive-only changes (or a version plan).
- Old-consumer/new-producer and new-consumer/old-producer both tested.
- Unknown fields/enum values tolerated by construction.
- Event/command naming and tense are correct per consumer intent.
