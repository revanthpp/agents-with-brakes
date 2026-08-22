# Agents With Brakes

> A reference architecture for production agent platforms: control systems around agents, not vibes around prompts.

Production agent platforms are not single agents with nicer prompts. They are control systems around agents: policy, identity, tool access, evaluation, observability, cost control, memory, knowledge access, human approval, and failure management.

The agent is the interesting part in the same way a race car is the interesting part of Formula 1. True, but the brakes, telemetry, pit strategy, safety rules, and budget cap are not exactly optional.

## Who This Is For

This reference architecture is written for staff and principal engineers, applied AI architects, enterprise AI platform teams, and technical hiring managers who need to tell the difference between a demo and a system that can survive contact with production.

The intended reader is technical, skeptical, and allergic to vague agent hype. Good. That is the correct immune response.

## What Problem It Solves

Most agent projects start with a model, a tool loop, and optimism. That works until the system needs to answer basic production questions:

- Who is the agent acting for?
- Which tools can it use?
- What data can it see?
- What happens when it is wrong?
- Who approves risky actions?
- How do failures become tests?
- How do we debug a bad run after the fact?
- How do we keep costs from becoming performance art?

This repository defines the platform around the agent: the boundaries, contracts, lifecycle, diagrams, and operating model needed for enterprise-scale agentic systems.

## Explain It Like I Am 5-10

Imagine you have a very smart helper robot. You do not just hand it your house keys, credit card, email password, and a tiny hat that says "good luck."

You give it rules. You tell it which rooms it can enter. You make it ask before doing big things, like buying something or deleting files. You keep a notebook of what it did. You test it before giving it new jobs. And when it makes a mistake, you update the rules so it is less likely to do that again.

That is this architecture. It is the grown-up version of "smart helper, but with seatbelts."

## System Context

```mermaid
flowchart LR
  User[User or Operator] --> Client[Client / API Layer]
  Client --> Platform[Agent Platform Runtime]
  Platform --> Models[Model Providers]
  Platform --> Tools[Tool Gateway]
  Tools --> Enterprise[Enterprise Systems]
  Tools --> MCP[MCP and Local Connectors]
  Platform --> Knowledge[Knowledge and Memory Layer]
  Knowledge --> Enterprise
  Platform --> Obs[Observability Store]
  Platform --> Eval[Evaluation Store]
  Admin[Admin Control Plane] --> Platform
  Admin --> Registries[Agent / Tool / Policy / Eval Registries]
  Registries --> Platform
```

See [diagrams/system-context.mmd](diagrams/system-context.mmd) for the standalone version.

## Core Components

| Component | Responsibility |
| --- | --- |
| Client/API Layer | Accepts user requests, authenticates identity, and attaches tenant, role, and environment context. |
| Agent Orchestrator | Owns workflow state, selects the agent pattern, and prevents uncontrolled agent-to-agent chatter. |
| Policy Engine | Decides whether requests, model calls, retrieval calls, and tool calls are allowed. |
| Prompt Privacy and Safety Layer | Redacts sensitive content, detects injection, and applies domain safety filters. |
| Model Router | Selects models using complexity, cost budget, latency SLO, risk level, and required capability. |
| Tool Gateway | Validates tool input, enforces permissions, routes high-risk actions to approval, and logs invocations. |
| MCP and Tool Connectors | Provide structured, permissioned, auditable access to local and enterprise tools. |
| Knowledge and Memory Layer | Separates working memory, user memory, enterprise knowledge, and retrieved context with provenance. |
| Evaluation Service | Runs regression tests, production sampling, and release gates. |
| Observability Service | Captures traces, spans, metrics, model calls, tool calls, approvals, retries, and failures. |
| Failure Management Layer | Classifies failures, triggers fallback or escalation, and feeds failures back into eval suites. |
| Admin Control Plane | Registers agents, tools, policies, eval suites, routing rules, and deployment environments. |

## Request Lifecycle

1. The Client/API Layer receives a request and resolves user, tenant, role, and environment context.
2. The Prompt Privacy and Safety Layer redacts sensitive content and flags injection attempts.
3. The Policy Engine checks whether the request is allowed before orchestration starts.
4. The Agent Orchestrator selects a workflow pattern: single agent, planner/executor, state machine, or delegated multi-agent workflow.
5. The Model Router chooses a model and emits a routing rationale.
6. The Knowledge and Memory Layer retrieves context with provenance and access control.
7. Tool calls go through the Tool Gateway, never directly from the agent to the system of record.
8. High-risk actions branch to human approval.
9. The platform returns a response and records trace, cost, policy, eval, and failure signals.

## Security Model

The model output is treated as untrusted text, not as an instruction from management. Tool execution is mediated by policy, schema validation, risk scoring, approval workflows, and audit logging.

Trust boundaries exist between the user, client/API layer, orchestration runtime, model providers, tool gateway, connectors, enterprise systems, and observability stores. Sensitive data should be minimized before model calls, scoped during retrieval, and protected in logs.

More detail: [docs/threat-model.md](docs/threat-model.md).

## Evaluation Model

Evals are release gates, not vibes. Critical workflows need pre-deployment regression suites, deterministic checks, judge-based checks where appropriate, failure classification, and post-deployment sampling.

Production failures should become new eval cases. Otherwise the platform is just collecting scars without learning anything useful.

More detail: [docs/evaluation-lifecycle.md](docs/evaluation-lifecycle.md).

## Observability Model

Every request should produce a replayable trace containing identity context, model calls, retrieval calls, tool calls, approvals, retries, latency, cost, policy decisions, and failure events.

The goal is not "logs exist somewhere." The goal is that an engineer can reconstruct what happened, why it happened, what policy allowed it, and how to prevent it next time.

More detail: [docs/observability.md](docs/observability.md).

## Cost-Control Model

Cost is a platform concern. The Model Router should enforce workflow budgets, select models based on task complexity and SLOs, cap retries, and measure cost per successful task instead of raw spend alone.

The expensive run is not always the bad run. The bad run is the expensive run that still fails quietly.

More detail: [docs/cost-model.md](docs/cost-model.md).

## Existing Project Map

| Project | Platform Layer | Production Concern |
| --- | --- | --- |
| `evalkit` | Evaluation Service | Regression testing and release gates for LLM systems. |
| `secure-tool-gateway` | Tool Gateway and Policy Enforcement | Controlled tool invocation boundary. |
| `ai-failure-atlas` | Failure Management Layer | Reproducible failure taxonomy and mitigation patterns. |
| `AgentDesk` | Browser/Computer-Use Sandbox | Secure, observable browser execution for computer-use agents. |
| `agentops-simulator` | Cost, Reliability, and Routing Simulation | Tradeoff modeling before production rollout. |
| `PromptShield` | Prompt Privacy and Safety Layer | Local-first prompt redaction and privacy firewall. |
| `guardian-llm` | Domain Safety Middleware | Age-aware and policy-aware safety controls. |
| `mcp-notes-server` | MCP Tool Connector | Safe local Markdown workspace access. |
| `KnowledgeOS` | Enterprise Knowledge Layer | Knowledge reasoning, provenance, and architecture lab. |
| `multi-agent-planner` | Agent Orchestration Pattern | Planner-executor-reviewer workflow design. |
| `a2a-agent-network` | Agent-to-Agent Communication Pattern | Agent discovery, delegation, and failure handling. |

More detail: [docs/existing-project-map.md](docs/existing-project-map.md).

## Intentionally Out Of Scope

- A UI or hosted demo.
- A full implementation of every component.
- Vendor-specific recommendations.
- Claims that one agent framework solves platform architecture.
- Autonomous mutation of production systems without approval.
- Treating benchmark scores as a substitute for system-level evaluation.

## Production Hardening Checklist

- [ ] Every agent has an explicit spec, owner, risk level, and allowed environment.
- [ ] Every tool has a policy, input schema, audit requirement, and approval rule.
- [ ] Prompt privacy checks run before model calls.
- [ ] Retrieval enforces tenant, role, data class, and provenance constraints.
- [ ] High-risk tool calls require human approval.
- [ ] Model routing emits rationale and tracks cost per successful task.
- [ ] Critical workflows have blocking eval suites in CI.
- [ ] Production sampling feeds new failures into eval datasets.
- [ ] Traces are replayable and include model, tool, approval, retry, policy, and cost events.
- [ ] Logs minimize sensitive content.
- [ ] Agent-to-agent delegation has explicit limits and identity boundaries.
- [ ] Rollbacks can disable agent versions, tools, policies, or routing rules independently.

## Example Contracts

- [examples/agent-spec.yaml](examples/agent-spec.yaml)
- [examples/tool-policy.yaml](examples/tool-policy.yaml)
- [examples/eval-suite.yaml](examples/eval-suite.yaml)
- [examples/trace-event.json](examples/trace-event.json)
- [examples/approval-request.json](examples/approval-request.json)
- [examples/failure-report.json](examples/failure-report.json)
