# ADR 0002: Enforce Policy Before Tool Execution

## Status

Accepted

## Decision

All tool calls must pass through policy enforcement before execution.

## Why

Agents propose actions using probabilistic model output. Production tools mutate real systems. Those two facts should not meet without adult supervision.

Policy enforcement must consider user identity, agent identity, tool scope, environment, data class, risk level, and approval requirements.

## Consequences

- Agents cannot directly invoke tools.
- Tool calls require structured arguments and schema validation.
- Denied actions are logged and visible in traces.
- High-risk actions can branch to human approval.
- Tool latency increases slightly, but the platform gains control, auditability, and rollback options.

