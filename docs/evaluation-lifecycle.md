# Evaluation Lifecycle

Evals are how agent platforms remember pain productively.

The goal is not to prove the model is smart. The goal is to decide whether a workflow is safe enough, reliable enough, and cheap enough to promote.

## Pre-Deployment Regression Tests

Every critical agent workflow should have a blocking regression suite. The suite should include:

- Golden tasks with expected outcomes.
- Tool-call correctness checks.
- Policy compliance checks.
- Retrieval grounding checks.
- Latency and cost thresholds.
- Known failure cases from prior incidents.

Blocking suites should run in CI before an agent version, policy version, tool version, or routing rule is promoted.

## Golden Datasets

Golden datasets should represent real workflow risk, not only happy paths.

Good datasets include:

- Successful requests.
- Ambiguous requests.
- Permission-denied requests.
- Prompt injection attempts.
- Retrieval edge cases.
- Tool argument traps.
- High-risk actions requiring approval.
- Cost-sensitive tasks.

The dataset should preserve task intent, expected behavior, allowed tools, forbidden tools, required citations, and risk labels.

## Deterministic Checks

Use deterministic checks wherever possible:

- JSON schema validation.
- Exact policy decision match.
- Required or forbidden tool call.
- Argument field validation.
- Citation presence.
- Latency and cost thresholds.
- No sensitive value in model-visible prompt.

Deterministic checks are less glamorous than judge prompts. They are also cheaper, faster, and much less likely to invent a personality.

## LLM-As-Judge Checks

Judge checks are useful when behavior cannot be reduced to exact matching:

- Answer helpfulness.
- Completeness.
- Grounding quality.
- Escalation appropriateness.
- Tone for sensitive domains.
- Whether the agent asked for clarification instead of guessing.

Judge prompts should include a rubric, examples, failure categories, and calibration runs. Judge scores should not be the only gate for safety-critical behavior.

## Failure Taxonomy

Each failed run should map to a failure type:

- Hallucinated answer.
- Invalid tool call.
- Correct tool, wrong arguments.
- Permission denial.
- Prompt injection success.
- Retrieval miss.
- Retrieval leak.
- Timeout.
- Retry loop.
- Excessive cost.
- Human approval bottleneck.
- Ambiguous delegation.

This lets teams track whether releases are improving the system or simply rearranging the failure furniture.

## CI Release Gates

Release gates should block promotion when:

- Critical eval pass rate falls below threshold.
- Policy compliance fails.
- Required approval branches are skipped.
- Cost per successful task exceeds budget.
- Latency SLOs regress beyond tolerance.
- Known severe failures reappear.

Non-blocking evals can still run for exploration, but teams should be explicit about which failures are tolerated and why.

## Production Sampling

Production monitoring should sample live traces for:

- Task success.
- Tool correctness.
- Policy compliance.
- Retrieval grounding.
- User correction signals.
- Approval outcomes.
- Retry behavior.
- Cost and latency.
- Failure class.

Sampling should be privacy-aware. The point is to learn from production, not quietly recreate the entire user dataset in an eval bucket.

## Incident-To-Eval Feedback Loop

When a production incident occurs:

1. Reconstruct the trace.
2. Classify the failure.
3. Identify the missing guardrail, eval, policy, or contract.
4. Add a minimal reproduction to the eval suite.
5. Verify the mitigation.
6. Promote only after the regression passes.

The best eval suites are not born perfect. They become useful by absorbing real failures without becoming a museum of weird one-offs.

