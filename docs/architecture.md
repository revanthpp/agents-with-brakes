# Architecture

## Why A Platform Is Needed

An enterprise agent system is not one model call with a loop around it. It is a runtime for making bounded decisions under uncertainty.

The platform exists because agents need access to tools, knowledge, identity, memory, and workflows. Each of those creates a failure mode. Tool access can mutate production data. Retrieval can leak restricted documents. Memory can preserve the wrong thing forever. Multi-agent delegation can turn into expensive confusion with a meeting invite.

The platform gives those risks names, boundaries, policies, tests, traces, and escalation paths.

## Key System Boundaries

| Boundary | Why It Exists |
| --- | --- |
| User to Client/API | Authenticates the user and attaches tenant, role, and environment context. |
| Client/API to Runtime | Prevents raw requests from entering orchestration without policy and privacy checks. |
| Runtime to Model Provider | Treats model calls as untrusted external execution. |
| Runtime to Tool Gateway | Prevents agents from directly invoking tools. |
| Tool Gateway to Enterprise Systems | Enforces schemas, permissions, approvals, and audit logging. |
| Runtime to Knowledge Layer | Applies provenance, access control, and retrieval constraints. |
| Runtime to Observability | Records enough detail for replay without turning logs into a data leak. |

## Runtime Plane

The runtime plane handles live requests. It includes:

- Client/API Layer.
- Prompt Privacy and Safety Layer.
- Policy Engine.
- Agent Orchestrator.
- Model Router.
- Tool Gateway.
- MCP and Tool Connectors.
- Knowledge and Memory Layer.
- Observability Service.
- Failure Management Layer.

The runtime plane should be boring in the best sense: deterministic where possible, policy-mediated, traceable, and hostile to surprise side effects.

## Control Plane

The control plane manages configuration and promotion. It includes:

- Agent registry.
- Tool registry.
- Policy registry.
- Eval suite registry.
- Model routing rules.
- Environment configuration.
- Release approvals.

The control plane answers: what is allowed to exist, where is it allowed to run, and what must pass before it moves forward?

## Request Lifecycle

1. A user submits a request through the Client/API Layer.
2. The platform resolves identity, tenant, role, and environment.
3. The Prompt Privacy and Safety Layer redacts sensitive content and flags unsafe input.
4. The Policy Engine evaluates the request against user, agent, data, and environment policy.
5. The Agent Orchestrator selects a workflow pattern.
6. The Model Router chooses a model based on complexity, budget, latency SLO, risk, and required capability.
7. The Knowledge Layer retrieves scoped context with provenance.
8. The agent proposes actions or tool calls.
9. The Tool Gateway validates arguments, checks permissions, scores risk, and branches to approval when required.
10. The tool executes through a connector if allowed.
11. The Observability Service records spans, metrics, costs, policy decisions, approvals, and failures.
12. The Failure Management Layer triggers retries, fallbacks, escalation, or eval updates.
13. The platform returns a response with appropriate citations, caveats, or action status.

## Trust Boundaries

The core rule is simple: model output is not trusted instruction.

The platform should assume:

- User input may contain prompt injection.
- Retrieved content may contain hostile instructions.
- Model output may be wrong, overconfident, or malformed.
- Tool arguments may be unsafe even when the selected tool is allowed.
- Logs can become sensitive data stores if nobody stops them.
- Agent-to-agent delegation can become privilege confusion.

This is not paranoia. It is just production engineering with fewer motivational posters.

## Data Flow

User requests enter with identity and tenant context. Before a model sees the prompt, the privacy layer minimizes sensitive content where possible. Retrieval requests pass through access checks and return context with source provenance. Tool calls are proposed by agents but executed only after policy, validation, risk scoring, and approval checks.

Telemetry flows out-of-band into observability and evaluation stores. It should include enough information to debug and replay behavior, but not raw sensitive data by default.

## Human-In-The-Loop Points

Human approval is required when an agent proposes actions that are expensive, irreversible, externally visible, legally sensitive, security-sensitive, or destructive.

Examples:

- Sending an email to a customer.
- Updating a CRM record.
- Deploying code.
- Deleting data.
- Changing permissions.
- Making a purchase.
- Accessing restricted documents.

The approval request should show the proposed action, rationale, inputs, risk reason, expected effect, and rollback path when one exists.

