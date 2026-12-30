# 05. Mistakes and lessons

These are mine. I kept them because each one changed how I work.

## Process

| Mistake | What actually happened | What I do now |
|---|---|---|
| Wrote times from memory | I remembered "about 2:02 to 2:03". Logs: 2:00:47 and 2:01:24. Same thing with the consent change (8:10 vs 8:08:04). | Take times from the logs |
| Trusted a status label | Connector said Disconnected while data was arriving (I missed this on my first quiz) | Confirm with a query |
| Concluded "nothing there" from one view | Incident hidden by the default priority filter. Group creation missing from Sentinel but present in Entra. | Check filters, time range and the source system first |

## Identity and billing

| Mistake | What actually happened | What I do now |
|---|---|---|
| Fixed billing on the wrong account | Checkout used the tenant's billing account, not my personal one | Ask which account the action runs as |
| License assignment failed | User had no usage location | Set usage location before licensing |
| Tried to edit my own MFA methods as admin | Entra blocks it in the admin center | Use a separate test account |

## Azure Policy

| Mistake | What actually happened | What I do now |
|---|---|---|
| Remediation ran on 0 of 0 resources | Location filter excluded the subscription (no region) | Select the subscription directly |

## Alerts and incidents

| Mistake | What actually happened | What I do now |
|---|---|---|
| Read alert times as event times | Alert times reflect the search window and arrival time | Read the event's `TimeGenerated` in related events |
| Assigned the alert, not the incident | They are separate records | Assign and classify the incident too |

## KQL

| Mistake | Fix |
|---|---|
| Used `ago(24h)` to get each row's arrival time | `ingestion_time()`. `ago()` is one fixed cutoff, the same for every row |
| Sorted `desc` for a timeline | `asc` for oldest first |
| Forgot `[0]` after `TargetResources` | It is a list; take the slot first, then the property |
| Expected `;` to run two queries | `;` separates statements (like `let`). Run separate queries separately |
