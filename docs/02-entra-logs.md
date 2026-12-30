# 02. Entra ID logs

## Licensing first

Entra audit logs can be exported on the Free tier. **Sign-in logs need Entra ID P1 or P2.** I started a Microsoft Entra Suite trial (it includes P2) to get them.

### Where it went wrong

1. **Checkout failed** with "We couldn't load your payment information" and later an authentication failure.
2. I gave `lumi.admin` the Billing profile contributor role on my personal billing profile. **It did not help.** Microsoft 365 checkout uses the tenant's own billing account, not my personal one.
3. What fixed it: adding a payment method **as lumi.admin**, so the buyer owned the payment method. The trial activated (25 licenses, CAD 0.00).
4. **License assignment then failed:** "invalid usage location". I set the usage location to Canada and assigned the license (1 of 25 used).
5. Cleanup: I removed the billing role I had added, since it was never needed.

**Lesson:** the first error message was accurate. The fix came from asking which account the action was actually using.

## Connecting the logs

I installed the Microsoft Entra ID solution (v3.3.23) and connected **7 log types**: Sign-in, Audit, Non-interactive sign-in, Service principal sign-in, Managed identity sign-in, User risk events, Risky users.

Left off on purpose: logs that need licenses I do not have (Workload Identities, Global Secure Access), and Microsoft Graph activity logs (high volume).

I verified the pipe on the Entra side too: the connector created a diagnostic setting sending to `law-soc-lab` only.

**Diagnostic settings only forward new events.** Anything before the connection (my license assignment, the usage location change) was not expected in Sentinel, and it was not there.

## Test events and results

- Interactive sign-in at about 11:45 AM
- New security group `sg-soc-lab-test` at about 11:49 AM

```kql
SigninLogs
| where TimeGenerated > ago(6h)
| where UserPrincipalName =~ "lumi.admin@contoso.onmicrosoft.com"
| project TimeGenerated, AppDisplayName, ResultType, AuthenticationRequirement, ConditionalAccessStatus
```

**4 rows.** The 11:4x sign-in had ResultType **50140**, the "Stay signed in?" prompt, which is an interrupt, not a failure. The rest were ResultType 0. All showed MFA and `ConditionalAccessStatus = notApplied` (no Conditional Access policies yet).

## A real collection gap

The group creation **did not show up** in Sentinel:

- `OperationName == "Add group"`: 0 rows.
- Searching AuditLogs over 48 hours for the group's object ID: 0 rows.

So I checked a second source. The group exists in Entra, and the Entra admin center audit log shows **Add group, Core Directory, Success at 11:49:31 AM**. The event happened. It was never collected.

The timeline query (16 rows over 48 hours) showed other services' events flowing at 11:4x that day, but **no Core Directory events until the next morning**. Core Directory events have arrived normally since then (including my test user creations on Dec 29).

**Status:** documented as a collection gap. Cause not determined. I have not yet narrowed it down further.

**Lesson:** when a query returns 0, check the source system before concluding nothing happened.
