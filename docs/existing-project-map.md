# Existing Project Map

The portfolio already covers many of the platform concerns. This repo ties them together so they read as a coherent architecture instead of a suspiciously well-organized junk drawer.

| Project | Platform Layer | Production Concern | V2 Upgrade |
| --- | --- | --- | --- |
| `evalkit` | Evaluation Service | Config-driven regression testing for LLM and agent workflows. | Add trace replay ingestion so production failures can become eval cases automatically. |
| `secure-tool-gateway` | Tool Gateway and Policy Enforcement | Tool invocation boundary with validation, permissions, and auditability. | Add policy simulation mode and approval workflow adapters. |
| `ai-failure-atlas` | Failure Management Layer | Reproducible taxonomy of LLM and agentic failure modes. | Connect each failure pattern to runnable eval fixtures and mitigation playbooks. |
| `AgentDesk` | Browser/Computer-Use Sandbox | Secure, observable, evaluable browser environment for computer-use agents. | Add enterprise policy hooks, recording redaction, and task replay exports. |
| `agentops-simulator` | Cost, Reliability, and Routing Simulation | Models cost, routing, reliability, guardrail, and observability tradeoffs. | Add import/export contracts aligned with model-router policies and eval gates. |
| `PromptShield` | Prompt Privacy and Safety Layer | Local-first privacy firewall for generative AI prompts. | Add structured redaction reports and policy-engine integration. |
| `guardian-llm` | Domain Safety Middleware | Age-aware safety policy for protected user contexts. | Generalize policy packs by domain, jurisdiction, and risk class. |
| `mcp-notes-server` | MCP Tool Connector | Safe local Markdown workspace access through MCP. | Add tenant-like workspace boundaries, audit logs, and tool-policy manifests. |
| `KnowledgeOS` | Enterprise Knowledge Layer | Educational lab for business knowledge reasoning, provenance, and architecture. | Add production-style access control, retrieval evals, and source-grounded trace events. |
| `multi-agent-planner` | Agent Orchestration Pattern | Planner-executor-reviewer workflow for bounded multi-step tasks. | Add orchestration limits, deadlock detection, and policy-aware role separation. |
| `a2a-agent-network` | Agent-to-Agent Communication Pattern | Agent Cards, JSON-RPC tasks, delegation, discovery, and failure handling. | Add identity propagation, delegation budgets, and privilege-boundary tests. |

## Architecture Coverage

The current projects cover evaluation, secure tool use, failure classification, browser agents, simulation, prompt privacy, safety middleware, MCP access, knowledge reasoning, multi-agent orchestration, and agent-to-agent protocols.

The missing center of gravity is the platform contract: the shared language that explains how those systems interact, where control is enforced, and how production readiness is measured.

That is the job of this repo.

## How To Read The Portfolio

Each existing project should map to at least one production concern:

- Safety and privacy before the model call.
- Policy before the tool call.
- Evaluation before release.
- Observability during runtime.
- Failure analysis after incidents.
- Cost modeling before scaling.
- Access control around knowledge and memory.
- Approval workflows around high-risk mutation.

If a project cannot answer which production concern it addresses, it is probably a demo. Demos are fine. They just should not be allowed near the steering wheel.

