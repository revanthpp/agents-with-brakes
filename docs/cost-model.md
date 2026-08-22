# Cost Model

Agent cost should be measured against useful work, not token bonfires.

## Token Budget By Workflow

Each workflow should define:

- Maximum input tokens.
- Maximum output tokens.
- Retrieval context limit.
- Tool-call iteration limit.
- Retry limit.
- Escalation threshold.
- Maximum cost per request.
- Maximum cost per successful task.

## Model Routing Rules

Routing should consider:

- Task complexity.
- Required capability.
- Risk level.
- Latency SLO.
- Cost budget.
- Context size.
- Tool-use requirement.
- Eval performance by model.

Every routing decision should emit a rationale. "The framework picked it" is not a rationale. It is a shrug in YAML.

## Cost Per Successful Task

Raw cost can be misleading. A cheap model that fails repeatedly may be more expensive than a stronger model that succeeds once.

Track:

- Cost per request.
- Cost per successful task.
- Cost per approved action.
- Cost per avoided escalation.
- Cost by failure class.
- Cost by retry path.

## Retry Cost

Retries need budgets and reasons. The platform should distinguish:

- Retry after tool timeout.
- Retry after model formatting error.
- Retry after retrieval miss.
- Retry after policy denial.
- Retry after approval timeout.

Unbounded retries are just a billing integration with anxiety.

## Guardrail Cost

Guardrails have runtime cost:

- Privacy scanning.
- Prompt injection detection.
- Policy checks.
- Judge-based validation.
- Secondary model reviews.

The right comparison is not "guardrails cost money." The right comparison is guardrail cost versus incident cost, rework cost, and failed-task cost.

## Observability Overhead

Tracing, redaction, storage, and replay all add overhead. Budget them explicitly:

- Trace payload size.
- Log retention.
- Redaction compute.
- Replay storage.
- Sampling rate.

## Budget Enforcement

Budgets should be enforced at runtime:

- Stop workflows before hard budget exhaustion.
- Downgrade model choice when safe.
- Ask for clarification when ambiguity would cause expensive exploration.
- Escalate when additional spend requires approval.
- Emit budget-exceeded failure events.

