# Sentinel SOC Lab (SC-200 prep)

I built this lab in my own Microsoft tenant, starting in December 2026, while preparing for the SC-200 (Microsoft Security Operations Analyst) exam. Everything in this repo is work I did myself in that tenant. The numbers come from the lab log I kept as I went, not from estimates.

I also wrote down what went wrong. Most of what I learned came from the mistakes, so they are part of the write-up, not hidden from it.

> Identifiers are redacted. The tenant appears as `contoso.onmicrosoft.com`. Tenant ID, subscription ID, object IDs, correlation IDs, IP addresses and billing details are removed.

## What I did

| Area | What I did | Details |
|---|---|---|
| Workspace | Log Analytics workspace + Microsoft Sentinel, onboarded to the Defender portal | [01-setup](docs/01-setup.md) |
| Azure Activity logs | Streamed with Azure Policy (DeployIfNotExists) and a managed identity, then traced every caller in the logs | [01-setup](docs/01-setup.md) |
| Entra ID logs | Licensed Entra ID P2 (Entra Suite trial), connected 7 log types, verified with KQL, found a collection gap | [02-entra-logs](docs/02-entra-logs.md) |
| Hardening | Turned off user consent to apps (consent phishing) and set up the admin consent workflow | [03-consent-hardening](docs/03-consent-hardening.md) |
| Detection | Deployed Microsoft's NRT template for authentication method changes on VIP accounts, built the watchlist it depends on, designed positive and negative tests, measured the timings, and triaged the alerts | [04-vip-detection](docs/04-vip-detection.md) |
| Automation | Automation rule that assigns and tags every incident from the VIP detection, tested twice and verified row by row in SecurityIncident | [06-automation](docs/06-automation.md) |

## Headline result

Rule: **NRT Authentication Methods Changed for VIP Users**, a Microsoft template (MITRE T1098, Persistence). I didn't write the query. My work was deploying it, giving it the watchlist it needs, and testing whether it really behaves as described.

| Test | Target | On VIP watchlist? | Alert? |
|---|---|---|---|
| Admin adds phone method | vip.test | Yes | Yes |
| Admin adds phone method | std.test | No | No |
| Admin deletes phone method | vip.test | Yes | Yes |
| Admin deletes phone method | std.test | No | No |

**4 test events, 2 alerts, 2 incidents, 0 alerts on the non-VIP account.**

Measured timeline for the first test (all times local, from the logs):

| Step | Time |
|---|---|
| I add the phone method (`TimeGenerated`) | 2:00:47 PM |
| Event arrives in the workspace (`ingestion_time()`) | 2:04:24 PM |
| Alert created | 2:06:26 PM |

About 5.5 minutes end to end: 3.5 minutes of ingestion delay, about 2 minutes for the rule.

## Mistakes I made, and what they taught me

The full list is in [docs/05-mistakes-and-lessons.md](docs/05-mistakes-and-lessons.md). The short version:

1. **I trusted my memory over the logs.** I remembered my test as "about 2:02 to 2:03". The logs said 2:00:47 and 2:01:24. I now write times from the logs.
2. **I thought there was no incident.** The queue's default Priority score filter (15 to 100) hid my incident, which scored 1.
3. **I read the alert's times as the event's times.** The alert header shows the rule's search window. The event's real time is in the related events.
4. **I assigned the alert, not the incident.** They are separate records. My classification on the alert did not copy to the incident either.
5. **I assumed I could add MFA methods to my own admin account in the admin center.** Entra blocks that. Self-service goes through My Sign-Ins.
6. **A remediation task "ran" on 0 of 0 resources.** The location filter excluded my subscription, because a subscription has no region.
7. **I fixed a billing error on the wrong billing account.** Checkout used the tenant's own billing account, not my personal one.

## Repo layout

```
docs/          Write-up, one file per part of the lab
kql/           Queries I ran, with what each one showed
detections/    Watchlist sample and notes on the rule
screenshots/   Blurred screenshots (see screenshots/README.md)
```

## Credits

The detection rule is Microsoft's template from the Microsoft Entra ID solution in the Sentinel Content hub. Microsoft's Sentinel content is published at [Azure/Azure-Sentinel](https://github.com/Azure/Azure-Sentinel). The watchlist, the tests, the measurements and the write-up are mine.

## Status

Work in progress. Done: automation rule (docs/06). Next: playbooks, then Defender for Endpoint on a test device.
