# 03. Consent hardening

## Why

Microsoft Security emailed an Entra recommendation: **Do not allow users to grant consent to unreliable applications.**

I checked the email was genuine (the link pointed to entra.microsoft.com with my own tenant ID) and then went to the admin center directly instead of clicking the link.

The risk is **consent phishing** (illicit consent grant, MITRE T1528). A user approves a malicious OAuth app, and the app keeps its token access even after the user's password is reset.

## What I changed (Dec 24, 2026)

| Setting | Before | After | Time |
|---|---|---|---|
| User consent for apps | Let Microsoft manage your consent settings (Recommended) | **Do not allow user consent** | 8:08 AM |
| Users can request admin consent | No | **Yes**, reviewer lumi.admin, requests expire after 30 days | about 8:13 AM |

I first wrote the change time as 8:10 from memory. AuditLogs said 8:08:04, so I corrected it.

## What the logs showed

One Save of the user consent setting produced **three** AuditLogs rows:

| Time | Activity | Target |
|---|---|---|
| 8:08:04 | Add role from template | User |
| 8:08:04 | Update role | User |
| 8:08:05 | Update authorization policy | Authorization Policy |

All three share the same **CorrelationId**. That is how I knew they were one action, not three. The role touched was the built-in default User role, not an admin role, so the change was benign.

```kql
AuditLogs
| where TimeGenerated > ago(48h)
| where CorrelationId == "<correlation id>"
| project TimeGenerated, ActivityDisplayName,
          Initiator = tostring(InitiatedBy.user.userPrincipalName),
          TargetType = tostring(TargetResources[0].type)
```

**Lesson:** `InitiatedBy` is an object and `TargetResources` is a list, so you need `tostring()`, dot paths and `[0]` to read them. CorrelationId shows when one click fans out into several rows.
