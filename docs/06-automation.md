# 06. Automation rule: assign and tag VIP incidents (Dec 31, 2026)

## Why

Triaging the detection tests by hand showed two gaps:

- Incident 1 had **no owner**. I had assigned the alert, not the incident, and the two are separate records.
- None of the incidents had **tags**, so there was no easy way to filter or report on them.

An automation rule can fix both the moment an incident is created.

## Standard or Enhanced?

The Defender portal now asks for a **rule type** first:

| | Enhanced rule | Standard rule |
|---|---|---|
| Scope | Tenant-level, across multiple workspaces | One workspace, "limited actions" |
| Works with | Defender cases, with full case support | The incident view of a case |

I chose **Standard**. I have one workspace, it's the classic Sentinel automation rule that Microsoft Learn documents, and its actions include the two I needed.

## The rule

| Setting | Value | Why |
|---|---|---|
| Trigger | When case (incident) is created | Owner and tags are incident properties, not alert properties |
| Condition | Analytic rule name contains "NRT Authentication Methods Changed for VIP Users" | Without a condition it would run on every incident. I used the rule name, not the title, because Defender's correlation can rename incidents |
| Action 1 | Assign owner: Lumi Admin | Fixes the missing owner |
| Action 2 | Add tags: `vip-mfa-change` | Makes the incidents filterable |
| Order / Expiration | 1 / Indefinite | Only rule; permanent |

**Create stayed greyed out at first.** I had picked both action types but hadn't given them values (no owner chosen, no tag typed). The portal counts an unfinished action as no action.

I left out **Add task**. Microsoft Learn notes that tasks added by automation rules show only in the Azure portal, and my Sentinel lives in the Defender portal.

## Tests

| Test | Change on vip.test | Incident | Owner | Tag | Clicks from me |
|---|---|---|---|---|---|
| 1 | Phone method added, about 4:01 PM | 5, created 4:07 PM | Lumi Admin | vip-mfa-change | 0 |
| 2 | Phone method deleted, about 5:16 PM | 6, created 5:23 PM | Lumi Admin | vip-mfa-change | 0 |

Both incidents show **Updated by: Automation rule**. Incidents 3 and 4, created earlier the same day before the rule existed, have no owner and no tags: the before-and-after in one view.

## Proof in KQL: one row per change

SecurityIncident writes a new row every time an incident changes. Incident 5 had three rows:

| Time | Owner | Labels | What happened |
|---|---|---|---|
| 4:07 PM | (empty) | `[]` | Incident created, so the trigger fires |
| 4:07:51 PM | Lumi Admin | `[]` | Action 1 ran |
| 4:07:54 PM | Lumi Admin | `vip-mfa-change` | Action 2 ran, 3 seconds later |

The actions ran in the order I set them.

```kql
SecurityIncident
| where TimeGenerated > ago(6h)
| where Title has "VIP"
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| project TimeGenerated, IncidentNumber, Owner = tostring(Owner.assignedTo), Labels
| order by IncidentNumber desc
```

`arg_max(TimeGenerated, *)` keeps the newest row for each incident, which is its current state.

## What I got wrong

- **My first Owner path was `Owner.user.userprincipalname`.** I copied the shape of AuditLogs' `InitiatedBy.user.userPrincipalName`. SecurityIncident's `Owner` has no `user` level, and property names are case-sensitive, so a wrong path returns empty instead of an error. The right path was `Owner.assignedTo`.
- **My time window was too short.** By the time I ran the query, the incident was just over an hour old, and `ago(1h)` would have missed it.

## What the rule deliberately doesn't do

Classification still says **Not set**. Automation rules can only set a classification when they close an incident, and a real MFA change on a VIP account should never be closed automatically. The rule handles the routine part (owner, tag). Deciding what actually happened stays with a person.
