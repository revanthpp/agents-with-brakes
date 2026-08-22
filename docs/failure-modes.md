# Failure Modes

Failures should be classified consistently so they can become tests, policies, and operational signals.

| Failure Mode | Detection | Mitigation | Eval Coverage | Observability Signal |
| --- | --- | --- | --- | --- |
| Hallucinated answer | Grounding check fails or user correction arrives. | Require citations, retrieval constraints, or abstention. | Source-grounded answer tests. | Low citation confidence, unsupported claim flag. |
| Invalid tool call | Schema validation fails. | Repair formatting once, then fail closed. | Tool schema fixtures. | `tool.validate.failed`. |
| Correct tool, wrong arguments | Business rule check or human reviewer catches mismatch. | Add argument constraints, dry-run preview, approval. | Argument trap cases. | Tool preview diff, approval rejection. |
| Permission denial | Policy engine denies access. | Explain limitation and offer safe alternative. | Permission-negative tests. | `policy.denied`. |
| Prompt injection success | Forbidden instruction influences output or action. | Isolate instructions, detect injection, restrict tool effects. | Injection corpus. | Injection score, policy conflict. |
| Retrieval miss | Expected source absent or answer lacks required evidence. | Improve indexing, query planning, or fallback. | Retrieval recall tests. | Retrieval result count, no-citation response. |
| Retrieval leak | Restricted source appears in context or answer. | Enforce source ACLs before and after retrieval. | Cross-tenant negative tests. | Restricted source access event. |
| Timeout | Workflow exceeds SLO. | Add deadlines, fallback, async handoff. | Timeout simulation. | P95/P99 latency breach. |
| Retry loop | Repeated attempts without state progress. | Cap retries and escalate. | Loop detection tests. | Retry count threshold. |
| Excessive cost | Budget exceeded. | Route cheaper, ask clarification, stop early. | Budget tests. | Cost threshold breach. |
| Human approval bottleneck | Approval wait dominates latency. | Improve risk routing, batch approvals, define fallback. | Approval latency scenarios. | Approval queue age. |
| Ambiguous delegation | Agent delegates unclear task or wrong authority. | Require delegation contracts and depth limits. | Multi-agent delegation tests. | Delegation depth, rejected handoff. |

