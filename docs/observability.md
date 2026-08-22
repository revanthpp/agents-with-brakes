# Observability

Agent observability needs to explain behavior, not merely prove that logs were emitted into the void.

## Trace Schema

A trace should include:

- Trace ID and request ID.
- User, tenant, role, and environment.
- Agent ID and version.
- Workflow pattern.
- Model calls and routing rationale.
- Retrieval calls and source provenance.
- Tool calls and policy decisions.
- Approval requests and outcomes.
- Retry, fallback, and escalation events.
- Latency, token usage, and cost.
- Failure classification.

## Required Spans

- `request.intake`
- `identity.resolve`
- `privacy.redact`
- `policy.evaluate`
- `orchestrator.plan`
- `model.route`
- `model.call`
- `knowledge.retrieve`
- `tool.propose`
- `tool.policy_check`
- `tool.validate`
- `approval.request`
- `tool.execute`
- `failure.classify`
- `response.finalize`

## Metrics

- Task success rate.
- Eval pass rate by workflow.
- Policy denial rate.
- Approval rate and approval latency.
- Tool error rate.
- Retrieval miss rate.
- Retry count.
- Cost per request.
- Cost per successful task.
- P50/P95/P99 latency.
- Failure rate by class.

## Logs

Logs should be structured, redacted, and correlated with trace IDs. Raw prompts and retrieved documents should not be logged by default.

Useful logs capture decisions:

- Why a model was selected.
- Why a policy allowed or denied an action.
- Why approval was required.
- Why a retry or fallback occurred.
- Why a failure was classified a certain way.

## Replay

Replay should reconstruct:

- The user request.
- The context visible to the model.
- The model output.
- The proposed tool calls.
- The policy decisions.
- The approval branch.
- The final response.

Replay does not mean re-running mutations against production. That way lies incident number two, and nobody needs a sequel that quickly.

## Incident Debugging Workflow

1. Locate the trace by request ID, user report, or failure alert.
2. Inspect model, retrieval, policy, and tool spans.
3. Identify the first bad decision, not only the final bad output.
4. Classify the failure.
5. Add or update eval coverage.
6. Patch the policy, prompt, tool schema, retrieval config, or orchestration rule.
7. Verify with replay and regression tests.

