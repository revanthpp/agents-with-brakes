# ADR 0001: Separate Runtime Plane From Control Plane

## Status

Accepted

## Decision

Separate the runtime plane that serves live agent requests from the control plane that manages agents, tools, policies, eval suites, routing rules, and deployment environments.

## Why

Runtime behavior must be fast, traceable, and policy-enforced. Control-plane behavior must be reviewable, versioned, and promotion-oriented. Mixing them makes it too easy for configuration changes to alter production behavior without gates.

## Consequences

- Agent, tool, policy, and eval versions can be promoted independently.
- Production changes can require review and eval gates.
- Runtime services depend on registry snapshots rather than ad hoc configuration.
- The platform needs version compatibility rules between runtime and control-plane contracts.

