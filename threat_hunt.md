# Microsoft Sentinel Incident Investigation | Week 8 Lab

> **Portfolio project | Simulated training telemetry, not professional SOC employment**  
> **Publication note:** All screenshots below are redacted to protect lab answers. The report intentionally omits actual IP addresses, user principal names, domains, and hostnames.

## Introduction

This project documents two investigations in a Microsoft Sentinel training workspace: suspicious authentication activity and a Solorigate-associated DNS detection. I used incident entities, KQL pivots, a predefined hunting query, and raw telemetry inspection to assess the evidence and recommend response actions. Findings reflect a controlled lab, not verified activity in a production organization.

## Incident report 1: Suspicious authentication activity

- **Severity recommendation:** High, provisionally. The combination of probing against disabled accounts and successful authentication to one account warrants urgent validation and containment if unauthorized access is confirmed.
- **Classification recommendation:** **Suspected true positive, pending validation.** The sign-in events are real within the training dataset, but authorization and compromise cannot be conclusively established from successful authentication alone. In the Defender portal, select **True positive** only after confirming malicious or unauthorized activity; otherwise document the supported classification.
- **Entities involved (types only):** Source IP address; user accounts; cloud applications.

### What happened

A Sentinel incident flagged an IP address attempting sign-ins against disabled accounts. A KQL pivot across sign-in logs showed failures across accounts and successful sign-ins associated with one user account. The pattern raises concern about unauthorized access, but the account owner's authorization and post-sign-in activity require verification.

### Investigation and evidence

1. Reviewed the incident and identified the source IP entity.
2. Inspected the custom sign-in table schema with `getschema` to validate field names and types.
3. Compared success and failure counts by account using `countif()`.
4. Inspected individual successful events and the accessed application fields.
5. Used a 180-day window because the lab telemetry was batch-loaded and may not appear in a default 24-hour search.

**Sanitized KQL: authentication summary**

```kql
SigninLogs_CL
| where IPAddress == "<SOURCE_IP>"
| summarize Successes = countif(ResultType == 0),
            Failures = countif(ResultType != 0)
  by UserPrincipalName_s
| sort by Successes desc
```

**Sanitized KQL: successful sign-ins**

```kql
SigninLogs_CL
| where IPAddress == "<SOURCE_IP>" and ResultType == 0
| project TimeGenerated, UserPrincipalName_s, AppDisplayName_s, ResultType
| sort by TimeGenerated asc
```

**Interpretation:** Successful sign-in telemetry is a stronger lead than failures alone, but it does not establish credential theft without context such as account-owner confirmation, MFA evidence, device information, and subsequent activity.

### Recommended actions

- **Containment:** Verify the sign-ins with the account owner and identity team; if unauthorized, revoke sessions and reset credentials; evaluate blocking or monitoring the source IP after checking for shared or legitimate infrastructure.
- **Remediation:** Confirm MFA enrollment and enforcement; investigate conditional-access outcomes and any risky authentication methods.
- **Follow-up:** Review account actions after sign-in, including changes to permissions, mail rules, application consent, and data access; preserve timestamps and evidence.

### MITRE ATT&CK mapping (hypotheses, not proof)

- **T1110.003 — Password Spraying:** Attempts across multiple accounts may fit password spraying, but the available evidence does not establish the exact credential strategy.
- **T1078 — Valid Accounts:** A successful sign-in could indicate abuse of valid credentials if later confirmed unauthorized.

## Incident report 2: Solorigate-associated DNS activity

- **Severity recommendation:** High, with escalation to Critical if compromise and active C2 are corroborated across affected endpoints.
- **Classification recommendation:** **Suspected true positive, pending host-level corroboration.** A known-domain match and named-pipe indicators justify investigation; DNS lookup alone does not prove an established C2 session or confirmed infection.
- **Entities involved (types only):** DNS domain; endpoint hosts; IP addresses; accounts; named-pipe artifact.

### What happened

A Sentinel analytics rule matched network or DNS telemetry against a predefined list of domains associated with Solorigate. The incident exposed a domain entity, and a separate inventory hunt returned results corresponding to **three hosts** in the lab. These indicators suggest a broader investigation scope, although additional endpoint validation is needed before asserting that every host was compromised.

### Investigation and evidence

1. Inspected the **Solorigate Network Beacon** incident and its domain entity.
2. Reviewed the analytics rule's KQL. It searches multiple sources, including `CommonSecurityLog`, `DnsEvents`, `imDns`, `VMConnection`, `DeviceNetworkEvents`, and two Azure Firewall categories in `AzureDiagnostics`.
3. Identified the rule as primarily **known-indicator matching**, not a statistical periodicity/beaconing detector: it compares observed domains with a fixed list.
4. Ran the predefined **Solorigate Inventory check** across a 180-day window. It checks Sysmon named-pipe events 17 and 18 and Windows Security event 5145 for a Solorigate-associated pipe indicator.
5. Reviewed the results and recorded **three hosts** as the reported scope. The query groups by host **and account**, so row count must not be confused with distinct host count.
6. Identified the raw DNS source table as `<DNS_SOURCE_TABLE>` using the schema and raw event views.

**Sanitized hunting-query excerpt** (indicator replaced to protect lab answers):

```kql
let timeframe = 180d;
union isfuzzy=true
(
    Event
    | where TimeGenerated >= ago(timeframe)
    | where Source == "Microsoft-Windows-Sysmon" and EventID in (17, 18)
    | extend EvData = parse_xml(EventData)
    | extend EventDetail = EvData.DataItem.EventData.Data
    | extend NamedPipe = EventDetail.[5].["#text"]
    | where NamedPipe contains "<PIPE_INDICATOR>"
),
(
    SecurityEvent_CL
    | where TimeGenerated >= ago(timeframe)
    | where EventID_s == "5145"
    | where AccessList_s has "%%4418"
    | where RelativeTargetName_g contains "<PIPE_INDICATOR>"
)
| extend timestamp = TimeGenerated, HostCustomEntity = Computer
| summarize arg_max(timestamp, *) by HostCustomEntity
```

> **Methodology note:** This excerpt is a **sanitized, simplified illustration**, not an exact reproduction of the lab's runnable query. The original used a host-and-account grouping. Although the lab describes DLL and named-pipe hunting, the supplied KQL explicitly tests the named-pipe indicator; DLL presence was not independently established by that query.

### Recommended actions

- **Containment:** Prioritize the three flagged hosts for endpoint triage; isolate systems where compromise is confirmed or sufficiently suspected; block the identified malicious domain or indicators under change-control procedures.
- **Remediation:** Validate file hashes, processes, named-pipe events, and network connections; assess credentials used on affected systems and rotate those at risk; remove malicious components using the incident-response playbook.
- **Follow-up:** Escalate to incident response, search for lateral movement and persistence, and verify that DNS and endpoint telemetry coverage is complete.

### MITRE ATT&CK mapping (hypotheses, not proof)

- **T1071.004 — Application Layer Protocol: DNS:** DNS activity associated with suspected C2 infrastructure is consistent with potential DNS-based command and control; a lookup is not proof of an active channel.
- **T1559 — Inter-Process Communication:** The named-pipe indicators are relevant to process communication; the observed telemetry alone does not prove adversary control.

## Detection pipeline: source to investigation

```mermaid
flowchart LR
    A[DNS product logs] --> B[Collection and ingestion]
    B --> C[Raw custom log table]
    C --> D[ASIM DNS parser / normalized view]
    D --> E[Scheduled analytics rule]
    E --> F[Alert and incident]
    F --> G[Analyst KQL hunt and scoping]
```

*Generic placeholder diagram; it does not expose the lab's specific resource names or answers.*

### How detection worked

1. **Origin:** The lab's DNS telemetry originated from a DNS security product and was stored in a custom `_CL` table. The source table was verified during the lab and is represented here as `<DNS_SOURCE_TABLE>` to protect the answer.
2. **Ingestion and normalization:** Raw records were available in the workspace. The rule references `imDns`, an ASIM DNS-normalized interface, as one of several detection paths. The exact ingestion connector and parser implementation were not independently verified.
3. **Analytics rule:** The rule unions several data sources and compares domain values with a predefined indicator list. `isfuzzy=true` allows the union to resolve when some sources are absent, but it cannot replace missing telemetry.
4. **Hunting scope:** The inventory hunt examined host events for a named-pipe indicator and returned evidence associated with three hosts.
5. **Missing or malformed data:** Without the relevant source, fields, or working normalization/parser, matching activity might not appear in the rule's results. A zero-result hunt is not evidence of absence until time range, syntax, collection, and retention are checked.

**Important nuance:** The rule is multi-source and not exclusively ASIM-based; the available code does not prove that its specific alert matched through `imDns` rather than another branch.

## Threat background

Microsoft's public Solorigate analysis describes a supply-chain compromise in which malicious code was inserted into a signed SolarWinds Orion component. The resulting backdoor supported covert communication and further attacker activity, making correlated DNS and endpoint evidence valuable for defenders.

Source: [Microsoft Security Blog: Analyzing Solorigate](https://www.microsoft.com/en-us/security/blog/2020/12/18/analyzing-solorigate-the-compromised-dll-file-that-started-a-sophisticated-cyberattack-and-how-microsoft-defender-helps-protect/)

MITRE reference: [MITRE ATT&CK](https://attack.mitre.org/)

## Three practical detection improvements

1. **Hunt-to-detection:** Convert the named-pipe hunting pattern into a scheduled rule after validating false-positive rates and stable fields. This would reduce reliance on manually running the inventory hunt after a DNS alert.
2. **Incident automation:** Add an automation rule to assign Solorigate-related incidents to an incident-response queue, enrich entities, and launch a review/approval playbook for containment. This improves triage speed without automatically isolating machines on a single DNS match.
3. **Detection coverage:** Map analytics rules and hunting queries to ATT&CK, verify IP/host/account entity mappings, and test DNS parser and endpoint-log availability. This exposes gaps where a rule appears deployed but its required telemetry is absent.

## Prioritization and conclusion

I would prioritize the Solorigate-associated incident for urgent investigation because the suspected C2 indicator and multi-host named-pipe hunt imply potentially broader endpoint exposure. The authentication incident also deserves prompt action because one account recorded successful sign-ins from the probing source; final severity and classification for both depend on confirming malicious intent and impact.

## Screenshot evidence (redacted)

These images preserve navigation and the investigation workflow while concealing lab-specific values. They are supporting screenshots, not a substitute for the findings above.

### 1. Incident queue

![Incident queue](screenshots/evidence_01.png)

### 2. Authentication incident entity

![Authentication incident entity](screenshots/evidence_02.png)

### 3. SigninLogs schema inspection

![SigninLogs schema inspection](screenshots/evidence_03.png)

### 4. Authentication success/failure aggregation

![Authentication success/failure aggregation](screenshots/evidence_04.png)

### 5. Successful authentication events

![Successful authentication events](screenshots/evidence_05.png)

### 6. Solorigate incident queue

![Solorigate incident queue](screenshots/evidence_06.png)

### 7. Solorigate domain entity

![Solorigate domain entity](screenshots/evidence_07.png)

### 8. Analytics rule view

![Analytics rule view](screenshots/evidence_08.png)

### 9. Inventory hunting query

![Inventory hunting query](screenshots/evidence_09.png)

### 10. Inventory query results

![Inventory query results](screenshots/evidence_10.png)

### 11. Raw alert events

![Raw alert events](screenshots/evidence_11.png)

### 12. DNS custom log verification

![DNS custom log verification](screenshots/evidence_12.png)

## Resume Line

> **Microsoft Sentinel lab project:** Investigated two simulated security incidents using KQL, assessed authentication activity linked to a probing IP, scoped Solorigate-associated indicators across three hosts, and documented triage, ATT&CK mapping, and containment recommendations.

*This describes training-lab work, not professional SOC employment.*

## Publication checklist

- [x] Two separate incident reports
- [x] Detection pipeline diagram with generic labels
- [x] ATT&CK technique mappings with rationale
- [x] Three detection/response recommendations
- [x] Priority-based conclusion and resume line
- [x] Screenshots with answer-bearing regions redacted
- [ ] Review all text and images against the course's answer-protection policy before publishing
- [ ] Confirm severity/classification choices if additional incident evidence becomes available
