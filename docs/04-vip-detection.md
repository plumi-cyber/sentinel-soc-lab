# 04. Detection: authentication methods changed on VIP accounts

## The rule

Microsoft template **NRT Authentication Methods Changed for VIP Users** (Microsoft Entra ID solution, template version 1.0.7, Medium, Persistence, T1098).

It reads AuditLogs for 7 security-info activities (for example "Admin registered security info" and "Admin deleted security info") and keeps only targets found in a watchlist called `VIPUsers`.

**Without that watchlist, the rule runs and never fires.** The filter has nothing to match against. That was the first thing I had to build.

Why it matters: an attacker who adds their own phone to an executive's account keeps access even after a password reset. An attacker who deletes the real owner's method locks them out of MFA and recovery.

## Test setup (Dec 29, 2026)

| Account | Role in the test | On watchlist? |
|---|---|---|
| vip.test | Positive test (should alert) | Yes |
| std.test | Negative test (should not alert) | No |
| lumi.admin | Me (also listed as a VIP) | Yes |

Both test users: Member, no roles, no licenses, sign-in blocked.

The watchlist (`VIPUsers`, SearchKey `User Principal Name`) has 2 rows. The watchlist page showed **0 rows** at first, but `_GetWatchlist('VIPUsers')` returned 2. The label lagged; the data was there.

## Rule settings

- **NRT** (near real time): runs every minute, no scheduling fields
- Trigger an alert for each event, suppression off
- 5 entity mappings: target account, actor account (name and AadUserId), app, IP
- Create incidents: on. Alert grouping: off

Active analytics rules: **0 before, 1 after.**

## Test 1: adding a phone method

I could not use my own account. "+ Add authentication method" was greyed out: **Entra does not let an admin edit their own methods in the admin center.** Self-service goes through My Sign-Ins, which texts a code, so a made-up number would not work. I dropped that test.

| Target | Event time | Alert? |
|---|---|---|
| vip.test | 2:00:47 PM | **Yes**, created 2:06:26 PM |
| std.test | 2:01:24 PM | **No** |

The alert showed both users: vip.test as the **target** and lumi.admin as the **actor**. That is the entity mapping working.

## Why the alert's times looked wrong

The alert said First activity **2:06:25 AM** and Last activity **2:04:25 PM**. Neither matched my event. I checked instead of guessing:

| What | Time | Source |
|---|---|---|
| Event happened | 2:00:47 PM | `TimeGenerated` |
| Event arrived | 2:04:24 PM | `ingestion_time()` |
| Alert EndTime | 2:04:25 PM | SecurityAlert |
| Alert created | 2:06:26 PM | SecurityAlert |
| Alert StartTime | 2:06:25 AM | SecurityAlert (12 hours before the alert) |

The alert's end time matches when the event **arrived**, not when it happened. NRT rules query on ingestion time. The 12-hour start matches the NRT 12-hour ingestion-delay window. That last point is my reading of the data; I have not found it stated in Microsoft's docs.

The event's real time is in the alert's related events, which come from the rule's own query (`Start = min(TimeGenerated)`).

## Test 2: deleting the phone methods (cleanup doubles as a test)

Entra asked me to confirm the delete but gave **no warning** that the account would be left without a phone method. Prevention is weak here, so detection carries the load.

| Target | Happened | Arrived | Delay | Alert? |
|---|---|---|---|---|
| vip.test | 5:18:52 PM | 5:24:38 PM | 5 min 46 s | **Yes**, incident created 5:27 PM |
| std.test | 5:19:27 PM | 5:21:57 PM | 2 min 30 s | **No** |

The two events **arrived out of order**. Ingestion delay is not a fixed number. To rebuild a timeline, sort by `TimeGenerated`, never by arrival.

## Test 3: a burst (Dec 31, 2026)

Someone on LinkedIn asked whether I had tested many events arriving at once. I had said that because the template summarizes by actor and target, several changes to the same VIP should collapse into one alert. So I tested it.

I added a phone method to vip.test and deleted it about 30 seconds later.

| Change | Happened | Arrived | Delay |
|---|---|---|---|
| Admin registered security info | 2:29:42 PM | 2:33:07 PM | 3 min 25 s |
| Admin deleted security info | 2:30:13 PM | 2:36:37 PM | 6 min 24 s |

**Result: 2 alerts, not 1.** Each alert's related events showed a single action, with Start and End equal to that one event's time.

The two changes happened 31 seconds apart but arrived 3.5 minutes apart. An NRT rule runs once a minute on what arrived in the previous minute, so they landed in different runs. The summarize can only group rows that are in the same run.

**What I got wrong:** "several changes in one run collapse into one alert" is true, but I can't control which run an event lands in. Ingestion delay decides that, and I've now measured it anywhere from 2.5 to 6.4 minutes for the same source.

Microsoft's NRT limits are worth knowing here too: no more than 50 NRT rules per customer, and up to 30 single-event alerts per run, with the 30th summarizing the rest ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/near-real-time-rules)).

## Triage

I resolved both alerts as **Informational, expected activity > Security testing**, with a comment giving the event time and the negative test result.

Not False positive: the rule was right. The activity was authorized.

What I found in the incident queue:

- **"No incident cases found"** at first. The default **Priority score 15 to 100** filter hid my incident, which scored 1.
- Resolving the only alert **closed the incident automatically** ("Updated by System").
- On incident 1, I had assigned the alert but not the incident, so the incident had **no owner**. On incident 2, I assigned the incident first.
- The incident's classification stayed **Not set**. Alert classification does not copy to the incident.

## Totals

**Dec 29: 4 test events, 2 alerts, 2 incidents, 0 alerts on the non-VIP account.**

**Dec 31 burst test: 2 events, 2 alerts** (one per NRT run).

## Screenshots

Evidence for each step is in [screenshots/](../screenshots/README.md), with identifiers blocked out.
