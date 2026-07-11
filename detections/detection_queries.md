# Detection Queries

These are illustrative KQL-style examples for a fictional environment.

## New Authentication Method Followed by Data Access

```kusto
AuditLogs
| where OperationName has_any ("authentication method", "security info")
| where Result =~ "success"
| project UserPrincipalName, TimeGenerated, IPAddress
| join kind=inner (
    OfficeActivity
    | where TimeGenerated > ago(24h)
    | where Operation in ("FileDownloaded", "FileAccessed")
    | summarize Downloads=count() by UserId, bin(TimeGenerated, 1h)
    | where Downloads > 100
) on $left.UserPrincipalName == $right.UserId
```

## Suspicious Inbox Rule

```kusto
OfficeActivity
| where OfficeWorkload == "Exchange"
| where Operation in ("New-InboxRule", "Set-InboxRule")
| where Parameters has_any ("security", "verification", "unusual sign-in", "RSS Feeds")
| project TimeGenerated, UserId, ClientIP, Parameters
```

## External User High-Volume Download

```kusto
OfficeActivity
| where OfficeWorkload == "SharePoint"
| where Operation == "FileDownloaded"
| where UserId contains "#EXT#"
| summarize DownloadCount=count(), Sites=dcount(Site_Url) by UserId, ClientIP, bin(TimeGenerated, 30m)
| where DownloadCount > 150 or Sites > 5
```

## Impossible Travel With Unmanaged Device

```kusto
SigninLogs
| where RiskLevelDuringSignIn in ("medium", "high")
| where DeviceDetail.isManaged == false
| where Status.errorCode == 0
| project TimeGenerated, UserPrincipalName, IPAddress, Location, RiskLevelDuringSignIn
```
