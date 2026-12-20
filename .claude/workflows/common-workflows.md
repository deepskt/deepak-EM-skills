# Common Workflows

Each workflow: trigger phrase → what to do → output shape.

## 1. Morning brief
**Trigger:** "morning brief"
1. Calendar: today's meetings (flag conflicts, prep needed).
2. Jira: newly assigned / newly commented / blocked on me.
3. Alerts: overnight incidents and alert-channel noise.
4. Chat: unread mentions in team spaces.
**Output:** ≤5 lines + "needs me today" list.

## 2. Meeting prep
**Trigger:** "prep for [meeting]"
- Pull recent chat from the relevant space, open Jira tickets, related MRs, last meeting notes.
**Output:** context (3 lines) · open decisions · **3 talking points** · asks.

## 3. Weekly team update
**Trigger:** "weekly update for [team/project]"
- MRs merged, tickets closed, carry-overs, incidents, upcoming risks.
**Output:** Drafted message (not sent) with Shipped / In-flight / Risks / Asks.

## 4. Send update to team
**Trigger:** "send [message] to [space] tagging [names]"
- Resolve IDs from teams.md, show draft, wait for approval, then send in-thread where relevant.

## 5. PR / MR review
- Fetch diff, linked ticket, pipeline status, and similar existing code.
- Review per principles/engineering.md. Report **Blockers / Should-fix / Nits(skip unless asked)**.
- Do not approve or merge without my go-ahead.

## 6. Sprint health check
- Pull sprint scope, completion rate, scope creep, blocked items, aging tickets.
**Output:** red/amber/green + top 3 risks + suggested actions.

## 7. 1:1 / performance prep
- Gather the person's shipped work, reviews given, incidents handled, feedback themes.
**Output:** wins · growth areas · questions to ask · evidence for promotion case (if relevant).

## 8. Experiment readout
- Pull metric definitions, exposure, guardrails, sample size, duration.
**Output:** result · confidence · risks (novelty, segment skew, instrumentation gaps) · recommendation: ship / extend / stop.

## 9. CX feedback triage
- Classify (bug / data / UX / expectation), reproduce, identify owner, draft reply.
**Output:** table of issue → verdict → owner → ETA.

## 10. On-call handover
- Open incidents, recurring alerts, pending follow-ups, risky deploys.
**Output:** handover note with links.

## 11. Technical design review
- Requirements → NFRs → boundaries → data/consistency → failure modes → observability → rollout/rollback.
**Output:** risks, questions, and recommended changes, with trade-offs explicit.
