# Screenshots

All from the Defender portal on Dec 29, 2026. The browser address bar is cropped off (it contained the tenant ID). Domains, IP addresses, object IDs and alert IDs are blocked out.

| File | What it shows |
|---|---|
| 01-alert-impacted-users.png | First alert: impacted users vip.test (target) and lumi.admin (actor) |
| 02-alert-rule-and-incident.png | Analytics rule details and the incident created for the alert |
| 03-alert-times-and-evidence.png | Alert First/Last activity (the search window, not the event time) and the IP evidence |
| 04-alert-details.png | Detection source NRT rules, service source Microsoft Sentinel, category Persistence |
| 05-hunting-add-events-timeline.png | AuditLogs: both "Admin registered security info" events, oldest first |
| 06-ingestion-time-query.png | TimeGenerated 2:00:47 PM vs ingestion_time() 2:04:24 PM |
| 07-securityalert-times.png | SecurityAlert StartTime, EndTime and TimeGenerated |
| 08-classification-options.png | Classification choices; I used Informational, expected activity > Security testing |
| 09-incident1-closed.png | Incident 1 closed, priority score 1, no owner |
| 10-hunting-delete-events-timeline.png | Delete events that arrived out of order |
| 11-alert2-related-events.png | Second alert's related events: the rule's own query output |
| 12-incident2-auto-closed.png | Incident 2 auto-closed by System, assigned to me, classification still Not set |

Before publishing, I blocked out anything that identifies my tenant or me: the tenant ID and domain, object and alert IDs, and IP addresses. I used solid boxes rather than blur, because blurred text can sometimes be recovered. Leaked IDs and IPs help an attacker pick a target, so I treat screenshots with the same care as logs.
