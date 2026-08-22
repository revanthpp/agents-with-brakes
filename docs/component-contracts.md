# Component Contracts

Component contracts make agent systems legible. They define what an agent is allowed to do, what a tool requires, how a run is evaluated, what a trace records, and how failures move back into engineering work.

Without contracts, the platform becomes a collection of good intentions and callback functions. That is a lifestyle choice, not an architecture.

## Agent Spec

Defines the agent identity, owner, risk level, allowed tools, allowed models, required eval suites, deployment environment, and orchestration pattern.

See [../examples/agent-spec.yaml](../examples/agent-spec.yaml).

## Tool Policy

Defines tool permissions, scopes, input schema, approval requirements, audit requirements, and environment restrictions.

See [../examples/tool-policy.yaml](../examples/tool-policy.yaml).

## Eval Suite

Defines dataset location, assertions, judge rubric, pass threshold, and blocking status.

See [../examples/eval-suite.yaml](../examples/eval-suite.yaml).

## Trace Event

Defines the minimum event shape needed for replay, debugging, cost analysis, and incident review.

See [../examples/trace-event.json](../examples/trace-event.json).

## Approval Request

Defines the human approval packet for high-risk actions: proposed action, risk reason, approver, decision, and expiry.

See [../examples/approval-request.json](../examples/approval-request.json).

## Failure Report

Defines how a failure is classified, mitigated, and converted into eval coverage.

See [../examples/failure-report.json](../examples/failure-report.json).

