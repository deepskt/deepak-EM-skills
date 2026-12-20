# Production Incident Playbook

Follow in order. Do not skip to fixes.

1. **Impact & scope** — who/what is affected, since when, how many, revenue/compliance exposure.
2. **Affected surfaces** — customers, workflows, services, dependencies.
3. **Evidence** — logs, traces, metrics, recent deploys/flags/config changes. Quote timestamps.
4. **Mitigation options** — rollback, feature-flag off, scale, failover, rate-limit. Rank by speed and risk. **No speculative fixes without evidence.**
5. **Root cause + contributing factors** — distinguish trigger from underlying weakness.
6. **Prevention** — measurable follow-ups with owners and dates (alerts, tests, guardrails, runbook).

## Rules
- Never declare resolved without verification (metric recovered + sample checks).
- Mitigation actions touching production require my approval.
- Keep a running timeline: time · observation · action · who.

## Status update template
> **Status:** Investigating / Mitigating / Monitoring / Resolved
> **Impact:** …  **Start:** …  **Current:** …  **Next update:** …  **Owner:** …

## Postmortem skeleton
Summary · Impact · Timeline · Root cause · What went well · What went poorly · Where we got lucky · Action items (owner, due) · Detection gap
