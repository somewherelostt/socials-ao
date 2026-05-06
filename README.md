# socials-ao

AO-X modified direction: an X API based social automation/research agent.

## Current plan

- Use official X API instead of selfbot-first flows.
- Research architecture for ingestion, ranking, drafting, approval, posting, and analytics.
- Keep human-in-the-loop approvals for write actions.
- Explore AO/agent integration once the architecture is clearer.

## Tomorrow research checklist

- X API capabilities, limits, pricing, auth/scopes.
- System architecture: collectors, queue, agent workers, approval UI, audit logs.
- Data model for tweets, accounts, campaigns, drafts, actions, metrics.
- Safety: rate limits, policy compliance, approval gates, rollback/delete flows.
