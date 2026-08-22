# ADR 0004: Require Human Approval For High-Risk Actions

## Status

Accepted

## Decision

High-risk mutation tools require human approval before execution.

## Why

Some actions are expensive, irreversible, regulated, customer-visible, security-sensitive, or destructive. A model can help prepare those actions, but approval should sit at the boundary where real-world consequences begin.

## Consequences

- Tool policies must define approval criteria.
- Approval requests need enough context for a human to decide quickly.
- Approval latency becomes an operational metric.
- Some workflows need fallback behavior when approval expires or is denied.
- The platform can support higher-risk automation without pretending risk disappeared.

