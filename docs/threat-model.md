# Threat Model

This threat model assumes the agent platform operates in an enterprise environment with authenticated users, scoped tools, private knowledge sources, and production systems that may be mutated by approved actions.

## Threats

| Threat | Attack Path | Impact | Mitigation | Residual Risk |
| --- | --- | --- | --- | --- |
| Prompt injection | User input or retrieved content tells the model to ignore policy, reveal secrets, or misuse tools. | Data leakage, unsafe actions, policy bypass attempts. | Treat model output as untrusted, isolate instructions from data, run injection detection, constrain tools by policy, and require citations for retrieval-grounded answers. | Novel injections may still influence model reasoning, especially in long contexts. |
| Data exfiltration | Agent retrieves sensitive data and sends it to an unauthorized user, model provider, or external tool. | Confidentiality breach and regulatory exposure. | Enforce tenant, role, data-class, and purpose checks before retrieval and tool calls; redact before model calls; log policy decisions. | Access-control bugs can still expose data if source systems are misclassified. |
| Over-permissioned tools | Agent identity has broad tool scopes that exceed the workflow need. | Accidental or malicious mutation across systems. | Use least-privilege tool scopes, environment-specific policies, approval gates, and periodic permission reviews. | Emergency exceptions and legacy tools can widen access over time. |
| Unauthorized retrieval | Agent retrieves documents outside the user's role or tenant. | Sensitive knowledge leakage and loss of provenance trust. | Apply retrieval policy before search, filter results after search, and preserve source-level authorization metadata. | Vector indexes can blur boundaries if built without access metadata. |
| Unsafe tool mutation | Agent calls the correct tool for the wrong record, amount, recipient, or environment. | Production data corruption, bad customer actions, financial loss. | Validate schemas, require idempotency keys, score risk, use dry-run previews, and require approval for high-risk mutations. | Valid-looking arguments can still encode bad business intent. |
| Agent-to-agent privilege escalation | A low-privilege agent delegates to a higher-privilege agent or hides intent in task payloads. | Policy bypass through delegation. | Propagate caller identity, enforce delegation policy, cap delegation depth, and evaluate task payloads before accepting delegated work. | Complex workflows may make intent hard to classify perfectly. |
| Logging sensitive data | Raw prompts, retrieved documents, or tool outputs are stored in observability systems. | Logs become a shadow data lake with worse permissions. | Redact telemetry, separate sensitive payload storage, use retention limits, and audit log access. | Debugging pressure can tempt teams to log too much. The temptation is undefeated unless policy helps. |
| Model output treated as trusted instruction | Downstream code executes model output directly or treats it as policy-authoritative. | Tool misuse, injection success, unsafe automation. | Require structured tool calls, schema validation, policy checks, and explicit execution boundaries. | Framework defaults may encourage direct tool loops without enough mediation. |

## Security Principles

- The model proposes; the platform disposes.
- Policy is checked before retrieval, model routing, and tool execution.
- Every tool call has an agent identity, user identity, environment, scope, and audit record.
- High-risk mutation requires human approval.
- Observability must support replay without becoming a leak.
- Delegation must preserve identity and privilege boundaries.

## Review Questions

- Can this agent read data the user cannot read directly?
- Can this agent mutate data without approval?
- Can retrieved content change tool behavior?
- Can one agent cause another agent to exceed its own authority?
- Can a production incident be replayed without exposing unnecessary sensitive data?
- Can an eval catch this class of failure before the next release?

