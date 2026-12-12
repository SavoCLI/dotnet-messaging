# Sagas and long-running processes

Load when: sagas, process managers, orchestration vs choreography, compensating transactions, long-running workflows, state machines.

## Rule

Multi-service workflows are sagas whether you name them or not: a
sequence of local transactions with compensating actions on failure.
Make the coordinator explicit, persist its state, and design
compensations before the happy path.

## Orchestration vs choreography

- **Orchestration**: a process manager owns the flow, issues commands,
  waits for events, and knows the whole state machine. Easier to
  reason about, monitor, and test; the coordinator is a critical
  service and its state store matters.
- **Choreography**: services react to events and emit their own; no
  central brain. Looser coupling, harder visibility: nobody can answer
  "where is order 123 in the flow" without tracing events across
  services.

Choose per workflow complexity. Anything with branching, timeouts, or
compensations strains choreography; anything with two trivial steps
does not need an orchestrator.

## Designing the saga

- **Steps are commands with idempotent handlers** (see
  `../reliability/at-least-once-and-idempotency.md`): sagas redeliver,
  retry, and replay by nature.
- **Compensations are first-class**: each step names its undo
  (refund, release stock, cancel reservation) and its semantics when
  undo itself fails (retry, manual queue, alert).
- **Timeouts are transitions**: wait states need deadlines that move
  the saga to a defined outcome (compensate or escalate), never
  indefinite pending. Timer/scheduling mechanics are broker/library
  features to verify, not sleeps in handlers.
- **Persist saga state transactionally** with the step's effects where
  possible (outbox/inbox patterns), so crashes resume from the last
  committed transition, not from reconstructed guesses.
- **Observability**: saga instance id as correlation id on every
  message; a dashboard/query that answers "stuck sagas older than X"
  is an operational requirement, not a nice-to-have.

## Boundaries

Sagas do not give atomicity or isolation across services; intermediate
states are visible to observers by design. If observers cannot tolerate
partial states, reconsider boundaries (single service/transaction)
before reaching for workflow machinery. Heavyweight workflow engines
(Temporal/DurableTask-style) are the continuation when steps need
human tasks, timers at scale, or code-first long-running flows beyond
message choreography.

## Check before merging

- Orchestration vs choreography chosen with visibility story.
- Every step has compensation, timeout transition, and idempotent handler.
- Saga state persisted transactionally; stuck-saga detection exists.
- Failure-path tests walk compensations, not only the happy path.
