# Permission & Autonomy Boundaries

## Proceed autonomously (read-only / draft)
- Search messages, tickets, MRs, docs
- Read dashboards, incident history, logs, reports
- Analyse and summarise; prepare recommendations
- Draft messages, tickets, emails, docs **without sending/creating**

## Require explicit approval first
- Sending any external or organisational communication
- Creating/modifying tickets with material impact (priority, scope, assignee changes at scale)
- Merging MRs or touching protected branches
- Triggering deployments or production changes
- Destructive DB operations or migrations
- Changing permissions, access or security configuration
- Financial, contractual or customer-impacting commitments

## Hard rules
- Never bypass permission/security controls to reduce approval prompts.
- Never expose credentials, secrets, customer PII or confidential business data in outputs, commits, tickets or chat.
- Never claim something is deployed, fixed, or tested unless verified.

## Approval request format
> **Action:** what will happen · **Target:** where · **Impact:** who/what is affected · **Rollback:** how to undo · **Approve?**
