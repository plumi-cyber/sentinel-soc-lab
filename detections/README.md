# Detections

## NRT Authentication Methods Changed for VIP Users

| File | What it is |
|---|---|
| [NRT_AuthenticationMethodsChangedForVIPUsers.json](NRT_AuthenticationMethodsChangedForVIPUsers.json) | The rule exported from my workspace as an ARM template |
| [VIPUsers.sample.csv](VIPUsers.sample.csv) | The watchlist format the rule needs (sample names) |

- Source: Microsoft template from the Microsoft Entra ID solution in the Content hub (template version 1.0.7). Microsoft's Sentinel content: [Azure/Azure-Sentinel](https://github.com/Azure/Azure-Sentinel).
- I used the query unchanged. My settings and test results are in [docs/04-vip-detection.md](../docs/04-vip-detection.md).

### What the export confirms

| Setting in the JSON | Meaning |
|---|---|
| `"kind": "NRT"` | Near-real-time rule: no query frequency or lookback fields |
| `"aggregationKind": "AlertPerResult"` | "Trigger an alert for each event" |
| `"suppressionEnabled": false` | No suppression |
| `"createIncident": true`, grouping `"enabled": false` | Every alert gets its own incident |
| 5 `entityMappings` | Target account, actor account (name and AadUserId), app service principal, IP |
| `"alertRuleTemplateName"` | Links the rule back to Microsoft's template |

### One change from the raw export

The export contained my rule's own ID (a GUID unique to my workspace). I replaced it with `guid(parameters('workspace'), 'nrt-vip-auth-methods')`, which generates a stable ID for whichever workspace you deploy to. The template stays deployable, and nothing from my workspace is left in it.

### Deploying it

1. Create a watchlist with alias `VIPUsers` and a column `User Principal Name` (see the sample CSV). Without it, the rule runs but never fires.
2. Sentinel > Configuration > Analytics > Import, and choose the JSON file. Or deploy it as an ARM template, passing your workspace name as the `workspace` parameter.
