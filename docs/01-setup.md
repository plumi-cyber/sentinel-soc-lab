# 01. Tenant, workspace and Azure Activity logs

## Starting point (Dec 20 to 21, 2026)

- Azure free account and a new tenant (`contoso.onmicrosoft.com`).
- A separate lab account, `lumi.admin`, with MFA. It holds Global Administrator (an Entra role) and Owner on the subscription (an Azure role). I kept these apart in my head from day one: Entra roles manage identities, Azure roles manage resources.
- Resource group `rg-soc-lab`, Log Analytics workspace `law-soc-lab` (Canada Central, Pay-as-you-go).
- Microsoft Sentinel enabled on the workspace. It was onboarded to the Defender portal automatically. In Sentinel settings > SIEM workspaces it showed as Primary, Connected.

Baseline before connecting anything: **0 data connectors**.

## Azure Activity logs through Azure Policy

I installed the Azure Activity solution from the Content hub (v3.2.2). It showed **Partially installed**: the connector and rule templates installed, the 2 workbooks did not. I left the workbooks for later instead of reinstalling everything.

To stream the logs I assigned the built-in policy **Configure Azure Activity logs to stream to specified Log Analytics workspace** at subscription scope:

- Effect: DeployIfNotExists
- System-assigned managed identity with **Monitoring Contributor** and **Log Analytics Contributor** (least privilege)

### Where it went wrong

The remediation task I ticked in the wizard was never created. Policy Overview showed 1 non-compliant resource and "Pending Remediation 1".

I created the task by hand. It **failed on 0 out of 0 resources**. The cause: the task's location filter was "All", and a subscription has no location, so the filter excluded it.

The second task used **Select specific resources to remediate** with the subscription ticked. It completed with **1 out of 1** remediated.

**Lesson:** DeployIfNotExists only acts on new or updated resources. Existing ones need a remediation task, and for a subscription-scope policy you have to pick the subscription directly.

## Proving the data was real

I added a tag (`purpose = sc200-lab`) to the resource group as a test event, then queried it:

```kql
AzureActivity
| where TimeGenerated > ago(2h)
| where OperationNameValue has "tags"
```

**2 rows** (Start and Success), caller `lumi.admin`, about 30 minutes after the change.

At the same time, the connector page still said **Disconnected** while showing 10 events received. I missed this on my first review quiz: confirm data with a query, not with the status label.

## Tracing every caller

I summarized AzureActivity by operation, caller and status and got **9 groups, 10 events**. Two callers were GUIDs instead of usernames. I resolved both in Entra ID > Enterprise applications:

| Caller | What it turned out to be | What it did |
|---|---|---|
| GUID 1 | Microsoft Azure Policy Insights (a Microsoft first-party app) | Triggered the DeployIfNotExists action |
| GUID 2 | The policy assignment's managed identity | Ran the deployment and created the diagnostic setting |
| lumi.admin | Me | The tag change |

The diagnostic setting the policy created sends all 8 activity log categories to the workspace. It does not appear in resource-group views, because it sits on the subscription.

**Lesson:** a GUID caller is a service principal or managed identity, and it can be a Microsoft service rather than a custom app.
