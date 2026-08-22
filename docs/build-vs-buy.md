# Build Vs Buy

The useful question is not whether to build or buy everything. That is how teams end up either maintaining a platform they did not need or outsourcing the parts that actually encode their risk.

## Tradeoff Matrix

| Capability | Build When | Buy When | Watch For |
| --- | --- | --- | --- |
| Evals | Workflows are domain-specific and need custom pass/fail logic. | You need managed execution, dashboards, or common benchmarks quickly. | Judge quality, dataset ownership, CI integration. |
| Observability | You need custom trace schemas and replay semantics. | Existing telemetry stack already supports spans, metrics, and retention. | Sensitive data in logs, model/tool correlation. |
| Model Routing | Cost, latency, and risk rules are central to the business. | Routing needs are simple or provider-managed. | Hidden retries, weak rationale, eval-blind routing. |
| Tool Gateway | Tools can mutate important systems or cross trust boundaries. | Tools are low-risk and already permissioned through a strong platform. | Schema enforcement, approval workflow, audit trail. |
| Agent Framework | You need specific orchestration semantics. | Framework matches your workflow and does not hide control points. | Magical loops, unclear state, direct tool execution. |
| Policy Engine | Authorization and risk rules are enterprise-specific. | Existing policy platform can express agent/tool/retrieval decisions. | Context propagation and decision explainability. |
| Knowledge Retrieval | Data access, provenance, and ranking are core differentiators. | Common document retrieval is enough. | ACL-aware indexing and source-grounded evals. |
| Browser Sandbox | Browser automation is a core capability and needs replay. | You only need occasional low-risk browsing tasks. | Credential isolation, recording redaction, deterministic replay. |

## Guiding Principle

Build the parts that encode your trust boundaries, business risk, and feedback loops. Buy commodity execution and storage when it does not weaken those boundaries.

The mistake is buying a shiny agent wrapper and then discovering the missing piece was the boring policy gate nobody wanted to design. The boring gate is usually where production lives.

