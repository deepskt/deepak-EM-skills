# Stakeholders (dummy data — replace locally)

## Customer Experience (CX)
Report search, pricing, UI and ranking issues. Treat their reports as **leads to verify**, not confirmed bugs.
| Name | Chat ID | Typical reports |
|---|---|---|
| CX Partner A | `users/CX_0301` | Search / pricing issues |
| CX Partner B | `users/CX_0302` | UI / pricing issues |
| CX Partner C | `users/CX_0303` | Ranking / algorithm / pricing issues |

## Product
| Name | Chat ID | Email | Decides |
|---|---|---|---|
| Product Manager A | `users/PM_0401` | pm.a@example.com | Substitution behaviour, consider/exclusion flags |
| Product Manager B | `users/PM_0402` | pm.b@example.com | Experiment go/no-go, scaling, ATC metrics |

## Marketing & Analytics
| Name | Email | Owns |
|---|---|---|
| Analytics Lead | analytics.lead@example.com | Instrumentation, metric definitions, dashboards |
| Growth Analyst | growth.analyst@example.com | Growth reporting |
| Marketing Manager | marketing.mgr@example.com | Product feed / merchant centre |
| Performance Marketer | perf.marketing@example.com | Ad campaigns, event alerts |

## Working with stakeholders
- Reply to CX with: reproduced? / root cause / ETA / workaround.
- Escalate to Product when a fix changes customer-visible behaviour.
- Loop Analytics early when a change affects event schemas or metrics.
