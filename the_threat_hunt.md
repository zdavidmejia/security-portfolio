# Find the Anomaly: Threat Hunt and Detection Gap Analysis

## Overview

This investigation was conducted in an Azure Log Analytics workspace as a simulated SOC threat hunt. The objective was to identify a potentially compromised account, determine how the activity occurred, evaluate available evidence, and identify why existing monitoring controls failed to alert defenders.

The investigation ultimately revealed:

- A user account exhibiting a brute-force authentication pattern.
- A successful sign-in following numerous failed attempts.
- A storage account whose diagnostic logging had been deleted.
- An alert rule whose threshold was configured too high to detect the attack.
- A workbook visualization that clearly displayed the anomaly despite the failed alert.

---

## Environment

- Azure Log Analytics Workspace
- Azure Monitor
- Azure Activity Logs
- Azure Workbooks
- KQL (Kusto Query Language)

---

# 1. Ticket Intake and Orientation

The investigation began with a handoff ticket identified as **SOC-1058**. Rather than assuming which table contained the information, a workspace-wide search was used to locate the analyst note associated with the case.

### Query

```kusto
search "SOC-1058"
```

### Screenshot

![Step 1 - Workspace Search](images/lab7/step_1.png)

### Findings

The search located a record inside a custom log table that would not have been obvious to an analyst unfamiliar with the workspace. This established the initial investigation context and demonstrated the value of global searches when entering an unfamiliar environment.

---

# 2. Threat Hunt: Finding the Outlier Account

The next objective was identifying which account exhibited abnormal authentication activity.

### Query

```kusto
LabSigninLogs_CL
| where TimeGenerated > ago(730d)
| where ResultType_d != 0
| summarize FailedSignins = count() by UserPrincipalName_s
| sort by FailedSignins desc
| take 10
```

### Screenshot

![Step 2 - Failed Sign-in Count](images/lab7/step_2.png)

### Investigation Method

Instead of searching for a specific user, the investigation followed a common threat hunting pattern:

1. Filter failed authentications.
2. Group events by account.
3. Count failures.
4. Sort results.
5. Review outliers.

This immediately surfaced one user whose failed sign-in count was significantly higher than the rest of the population.

---

# 3. Reconstructing the Login Timeline

After identifying the suspicious account, the authentication timeline was reconstructed.

### Query

```kusto
LabSigninLogs_CL
| where TimeGenerated > ago(730d)
| where UserPrincipalName_s == "<suspicious user>"
| project TimeGenerated, ResultType_d, IPAddress_s, AppDisplayName_s
| sort by TimeGenerated asc
```

### Screenshot

![Step 2.1 - Authentication Timeline](images/lab7/step_2.1.png).

### Query

```kusto
LabSigninLogs_CL
| getschema
```

### Screenshot

![Step 2.22](images/lab7/step_2.22.png)

This revealed additional investigative fields including:

- UserAgent_s
- IPAddress_s
- AppDisplayName_s
- Location_s

### Enriched Timeline

The UserAgent_s field was added to the query to gather more context around the successful authentication.

### Screenshot

![Step 2.3](images/lab7/step_2.3.png)

### Findings

The account displayed a classic brute-force signature:

- Large numbers of failed sign-ins.
- Consistent authentication errors.
- Eventual successful authentication.

This pattern strongly suggested credential guessing activity.

---

# 4. Gap Analysis #1: Missing Diagnostic Logging

Following successful authentication, the next question was:

> What resources did the account access?

Before reviewing resource activity, logging coverage was evaluated.

### Storage Account Diagnostic Settings

The storage account contained no active diagnostic settings.

### Screenshot

![Step 3](images/lab7/step_3.png)

This raised an important question:

> Were logging settings never enabled, or were they removed?

---

## Azure Activity Investigation

Because administrative actions are recorded in AzureActivity logs, the investigation pivoted there.

### Screenshot

![Step 3.1](images/lab7/step_3.1.png)

The search was narrowed to diagnostic setting deletions.

### Screenshot

![Step 3.2](images/lab7/step_3.2.png)

Finally, the ResourceId field was examined to identify the deleted setting.

### Screenshot

![Step 3.3](images/lab7/step_3.3.png)

### Findings

A diagnostic setting deletion event was identified.

This created a major visibility gap because defenders lost:

- StorageRead logs
- StorageWrite logs
- StorageDelete logs
- Caller IP visibility
- Authentication method visibility

This aligns with a defense evasion technique in which an attacker disables logging before conducting follow-on activity.

---

# 5. Gap Analysis #2: Alert Threshold Failure

Although the sign-in data existed, no alert was generated.

The investigation shifted to the alert rule responsible for detecting excessive failed authentications.

### Screenshot

![Step 4](images/lab7/step_4.png)

### Alert Query

The rule counted failed sign-ins and generated an alert only when a configured threshold was exceeded.

### Screenshot

![Step 4.1](images/lab7/step_4.1.png)

### Findings

The suspicious account clearly exhibited abnormal sign-in activity.

However, the alert threshold was configured significantly higher than the observed attack volume.

As a result:

- Logging worked.
- Data was collected.
- The attack was visible.
- No alert was triggered.

The detection logic existed but was tuned above the attack volume.

---

# 6. Workbook Validation

The final validation step reviewed the Sign-Ins Anomaly workbook.

### Screenshot

![Step 5](images/lab7/step_5.png)

### Workbook Dashboard

![Step 5.1](images/lab7/step_5.1.png)

### Findings

The workbook visualization immediately exposed a large authentication spike that stood far above normal baseline activity.

This demonstrated that:

- The anomaly remained visible in the data.
- Human review could still detect it.
- Dashboards and workbooks provide valuable backup visibility when alert rules fail.

---

# Remediation Recommendations

1. Re-enable the storage account diagnostic settings.

2. Apply Azure Policy to automatically deploy required diagnostic settings and flag non-compliant resources.

3. Create an Azure Activity alert for diagnostic-setting deletion events.

4. Retune failed sign-in alerts by using more targeted thresholds and user-specific baselines.

5. Maintain workbook-based visibility to identify anomalies that may fall below automated alert thresholds.

---

# Conclusion

This investigation followed a complete SOC-style workflow:

- Oriented within an unfamiliar workspace.
- Identified a suspicious account using KQL.
- Reconstructed a brute-force authentication timeline.
- Discovered a critical logging visibility gap.
- Identified an ineffective alert threshold.
- Confirmed findings through workbook visualization.

The exercise demonstrated not only how to investigate suspicious activity, but also how to evaluate the effectiveness of the monitoring and detection systems themselves.

---

## Resume Line

> Conducted a threat hunt in Azure Log Analytics using KQL to identify a brute-force account compromise, reconstruct authentication activity, investigate Azure Activity logs, uncover a disabled storage diagnostic logging configuration, and identify an alert threshold tuning gap that prevented automated detection.
