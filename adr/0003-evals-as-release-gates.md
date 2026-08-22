# ADR 0003: Use Evals As Release Gates

## Status

Accepted

## Decision

Critical agent workflows require blocking eval suites before deployment promotion.

## Why

Prompt, model, tool, policy, and routing changes can all alter behavior. Treating these changes as harmless because they are "not code" is how teams get surprised in production.

Evals provide regression coverage for task success, policy compliance, tool correctness, retrieval grounding, latency, cost, and known failure modes.

## Consequences

- Releases can be blocked by eval failures.
- Production incidents must feed new cases into eval suites.
- Teams need to maintain datasets and rubrics as first-class artifacts.
- Non-critical workflows can still use non-blocking evals, but the risk acceptance must be explicit.

