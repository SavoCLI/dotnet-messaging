# Schema registries and compatibility modes

Load when: schema registry, Avro, protobuf compatibility, BACKWARD FORWARD FULL compatibility, breaking schema changes, Confluent Schema Registry.

## Rule

A schema registry turns compatibility from convention into a gate:
register subjects with a compatibility mode, let CI reject breaking
changes before deploy, and know exactly which direction your consumers
and producers can roll.

## Compatibility modes, precisely

- **BACKWARD**: new consumers can read old data. (New schema reads data
  written with the previous schema.) Required when consumers deploy
  before producers drain old topics.
- **FORWARD**: old consumers can read new data. Required when producers
  deploy first.
- **FULL**: both directions, the safe default for independently
  deploying producers/consumers.
- **NONE**: no checks. Acceptable only for ephemeral/internal topics
  where all sides deploy atomically, which is rarer than believed.

Mode is per subject/topic, not global folklore. Test that the mode you
think you set is the mode the registry enforces.

## Operating the registry

- Subjects are stable names per topic/schema role; auto-register only
  from CI with the same schemas reviewed in PRs, never from developer
  laptops with ad-hoc versions.
- Deletes/transitive checks: `*_TRANSITIVE` modes check against all
  prior versions, which is what retained logs and slow consumers
  actually require. Non-transitive checks pass changes that break
  data still sitting in retention.
- Registry availability is on the production path for producers
  (validation at publish/register time); cache resolved schemas
  client-side per the vendor guidance so registry blips do not become
  publish outages, within the staleness you accept.

## Boundaries

Registries govern serialization schemas, not semantics: renaming a
field's meaning with the same type passes every compatibility check
and breaks every consumer. Read schema diffs like API diffs (see the
dotnet-http pack), including default value changes.

## Check before merging

- Compatibility mode named per subject with deploy-order justification.
- Transitive checks enabled where retention/rollout windows require.
- Schema changes diffed in the PR; breaking ones versioned.
- Registry outage behaviour (cache, fail mode) tested/decided.
