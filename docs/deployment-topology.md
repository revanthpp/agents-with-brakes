# Deployment Topology

Agent platforms need environment separation because prompts, policies, tools, and evals all change behavior. Shipping a new prompt to production without gates is still a deployment, even if it feels like editing a sticky note.

## Environments

- Dev: local experimentation, non-production data, non-blocking evals.
- Staging: production-like policies, synthetic or approved test data, blocking eval gates.
- Production: versioned agents, approved tools, enforced policies, monitored traces.

## Promotion Flow

1. Register or update an agent version.
2. Register tool and policy dependencies.
3. Run required eval suites.
4. Review cost and latency deltas.
5. Promote through staging.
6. Enable production traffic gradually.
7. Monitor sampling and failure signals.

## Registries

- Policy registry controls allowed actions.
- Agent registry controls agent versions and ownership.
- Tool registry controls schemas, scopes, and environments.
- Eval registry controls release gates.

## Rollback Strategy

Rollbacks should be granular:

- Disable an agent version.
- Revert model routing rules.
- Disable a tool.
- Tighten a policy.
- Roll back a connector version.
- Increase approval requirements.

The platform should not require a full application rollback to stop one agent from doing one questionable thing with one tool.

