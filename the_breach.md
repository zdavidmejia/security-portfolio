# The Breach | Azure Cloud Incident After-Action Report

**Case:** The Breach  
**Environment:** Mad Hat Labs Production (training tenant)  
**Report type:** Post-incident reconstruction / portfolio lab  
**Analyst:** David Mejia  
**Status:** Investigation stages completed; recommended eradication and detection rules are **not deployed**  
**Classification:** Training exercise. All names, identities, and indicators below are lab artifacts. Do not interpret this as a real-world disclosure.

> **Evidence convention:** **Observed** means shown by a portal setting, exported RBAC assignment, or query result. **Briefed** means described in the exercise but not independently proven by available telemetry. **Inferred** means a reasoned conclusion requiring corroboration. Screenshots are referenced by their original filenames; place them in `screenshots/` when publishing. Do not upload secret values, live tokens, or unredacted personal information.

## 1. Executive summary

An attacker used a phished employee identity to access the Azure tenant and establish a rogue application identity with a long-lived credential and Key Vault permissions. The attacker retrieved a storage connection-string secret and, according to the incident briefing, collected customer PII from a legacy blob container before transferring it through DNS queries to an external domain. The investigation correlated Entra sign-in records, application metadata, Azure RBAC exports, Key Vault audit events, storage diagnostic settings, and DNS hunting results, while the SOC's disabling of the service principal was confirmed in the portal. The response must now remove residual credentials and grants, strengthen phishing-resistant authentication and app governance, enforce storage diagnostics, and deploy identity, secret-access, and DNS detections.

## 2. Scope, evidence, and confidence

- **Access:** Reader on `rg-madhat-lab-chap10`; Sentinel Reader on the lab workspace; Security Reader elsewhere. No live remediation or analytic rule deployment was performed.
- **Identity telemetry:** `SigninLogs_LAB_CL` in Defender Advanced Hunting, with `TimeGenerated > ago(180d)`.
- **Vault telemetry:** `AzureDiagnostics` in the **Logs** blade of `law-madhatlabs-sentinel-cus` (not the Defender Advanced Hunting custom table).
- **DNS telemetry:** `DnsEvents_LAB_CL` in Defender Advanced Hunting.
- **Evidence limitations:** Blob diagnostic settings were absent on the targeted legacy account. The container list establishes the target, but does not by itself prove the download or its size. DNS patterns support tunneling, but do not prove the exact bytes transmitted. The phishing mechanism, Cloud PC pivot, and blocked bulk HTTPS are from the briefing. Some lab timestamps are clustered and cannot establish fine-grained ordering.
- **Identifier discipline:** App registration **object ID**, enterprise application's **service principal object ID**, and **application/client ID** are different. Azure RBAC was correlated with the service principal object ID; Key Vault audit caller identity with the client ID.

## 3. Reconstructed kill chain and timeline

| Stage / ATT&CK tactic | Activity and timing | Evidence source / artifact | Control that should have stopped or alerted | Confidence |
|---|---|---|---|---|
| **1. Entry / Initial Access** | Phished user `dwright@madhatlabs.io` (<Person>Dana Wright</Person> in lab). On **2026-07-26 ~14:08** the sign-in dataset shows **62 failures** from `185.220.101.47` (São Paulo) in one hourly bin and **one success** from that IP, versus Austin activity from `198.51.100.20`. | `SigninLogs_LAB_CL`; `stage_1.5.query.png`, `stage_1.6.query.png`, `stage_1.7.query.png`, `stage_1.8.quey.png`, `stage1.9.png`, `stage_1.10.query.png`, `stage1.11.query.png` | Phishing-resistant MFA, sign-in risk policy, correlated burst-then-success alert | Observed sign-in pattern; phishing is briefed |
| **2. Foothold / Persistence** | `MadHatLabs-BackUp-Sync-Service` app registration appeared **2026-07-26**, matching the anomalous sign-in date. | Entra ID → App registrations → All applications; `stage_2.png` | Restrict user app registration and consent; monitor new applications and owners | Observed app/date; creator attribution requires audit log |
| **3. Persist / Persistence** | Rogue app had a client secret expiring **2099-12-31** (description shown as **Backup credential**). | App registrations → Certificates & secrets; `stage_3.png` | Credential-lifetime governance, credential-addition alert | Observed |
| **4. Escalate / Privilege Escalation** | Service principal granted **Key Vault Secrets User** on `kv-madhat-lab-chap10`; principal object ID `c5403e8b-f903-4785-be52-b0627267184a` matched the Enterprise application. | Key Vault IAM exported role assignments + Entra Enterprise applications; `stage_4.png`, `stage_4.1.png`, `image.png` | Privileged role-assignment approval and alerting; least-privilege review | Observed matching identifiers |
| **5. Evade / Defense Evasion (environmental gap)** | `stmadhatlegacy` had **no configured diagnostic settings** for account, blob, queue, table, or file; comparison account `stmadhatproddata` had **Blob** diagnostics enabled. **The attacker did not disable logging.** | Storage account → Diagnostic settings; `stage_5.png`, `stage_5.1.png` | Azure Policy enforcing Blob diagnostics and drift auditing | Observed configuration; attacker selection is briefed |
| **6. Credential access / Credential Access** | Successful `SecretGet` by client ID `58dbc87c-5b75-484a-9042-831feb094a16` for `customer-database-connection-string` on `kv-madhat-lab-chap10`. | `AzureDiagnostics` in `law-madhatlabs-sentinel-cus`; `stage_6.png` | First-time application secret-read detection, vault authorization review | Observed successful read |
| **7. Collect / Collection** | Targeted `customer-pii-export` in `stmadhatlegacy`. Briefing says direct external download failed, then attacker used the employee's Cloud PC inside the trusted VNet to download PII locally. | Storage → Containers; `stage_7.png`; Cloud PC sequence from lab briefing | Conditional Access / Cloud PC session protection, storage data-plane logging, constrained network access | Container observed; transfer path briefed |
| **8. Exfil / Exfiltration** | DNS telemetry on **2026-07-26 20:06:48** showed long encoded-looking labels under `exfil-c2.badactor.io`, primarily TXT queries. Domain `badactor.io` had **700 queries / 700 unique hostnames**, with **542** leftmost labels ≥50 characters (max **56**). | `DnsEvents_LAB_CL`; pasted Advanced Hunting query results in lab notes (add screenshot if available) | DNS tunnel analytics and egress DNS monitoring | Observed DNS pattern; exact data volume unproven |
| **9. Contain / Response action (not an attacker tactic)** | SOC disabled the rogue Enterprise application; **Enabled for users to sign-in: Disabled** (user-observed). | Entra ID → Enterprise applications → Properties; `stage_9.png` (upload pending) | SOC containment, plus token/session review | User-observed setting |
| **10. Report / Response action (not an attacker tactic)** | Final lab flag found in `stmadhatproddata` → `case-closed` → `case-closed.txt`; this report documents findings and actions. | Storage → Containers → blob text; `stage_10.png` (if captured) | Formal closure and remediation tracking | User-confirmed flag, not independent report review |

> **Chronology caveat:** The Stage 8 DNS sample is dated July 26, while the exercise's illustrative DNS packet is dated July 27. Do not silently replace observed event times with the narrative's example. Validate timestamp/time-zone alignment and activity chronology if fuller logs become available.

### Kill-chain diagram (placeholder labels only)

```mermaid
flowchart LR
  A["1 Entry<br/>Sign-in logs ⚠"] --> B["2 Foothold<br/>App registrations ⚠"]
  B --> C["3 Persist<br/>App credentials ⚠"]
  C --> D["4 Escalate<br/>Vault IAM ⚠"]
  D --> E["5 Logging gap<br/>Storage diagnostics ⚠"]
  E --> F["6 Secret read<br/>Vault audit ⚠"]
  F --> G["7 Collection<br/>Container inventory ⚠"]
  G --> H["8 DNS exfil<br/>DNS events ⚠"]
  H --> I["9 Containment<br/>Enterprise app status"]
  I --> J["10 Report<br/>Case closure"]
```

**⚠ = a detection/control opportunity that did not produce an effective alert during the attack, according to the lab briefing.** Stage 5 is a pre-existing logging gap, not a log-disabling technique. The diagram intentionally uses placeholders, not actual account names, IPs, secret names, or domains.

## 4. Investigation record and KQL

### Stage 1: Sign-in hunt

**Where:** Defender portal → Advanced hunting → `SigninLogs_LAB_CL`. **What was run:** progressive account totals, failures by user/IP, hourly bins, then location/result and UPN inspection. The following compact query combines the burst and same-IP success conditions; verify the final output against the account's previous city/country history.

```kql
let Logs = SigninLogs_LAB_CL
| where TimeGenerated > ago(180d)
| extend ResultCode = tostring(ResultType);
let Bursts = Logs
| summarize Failures=countif(ResultCode != "0"),
            Successes=countif(ResultCode == "0"),
            Cities=make_set(City, 20)
  by UserPrincipalName, IPAddress, Hour=bin(TimeGenerated, 1h)
| where Failures >= 30 and Successes >= 1;
Bursts
| join kind=inner (
    Logs | where ResultCode == "0"
    | project UserPrincipalName, IPAddress, SuccessTime=TimeGenerated, SuccessCity=City
  ) on UserPrincipalName, IPAddress
| where SuccessTime between (Hour .. Hour + 1h)
| project UserPrincipalName, IPAddress, Hour, Failures, Successes, SuccessTime, SuccessCity, Cities
| order by Failures desc
```

**Historical location cross-check:**

```kql
SigninLogs_LAB_CL
| where TimeGenerated > ago(180d)
| where UserPrincipalName == "dwright@madhatlabs.io"
| summarize Events=count(), FirstSeen=min(TimeGenerated), LastSeen=max(TimeGenerated)
    by City, IPAddress, ResultType
| order by FirstSeen asc
```

**Why simpler KQL misleads:** Sorting only by failure volume or travel anomalies misses the required correlation of a concentrated same-IP failure burst with a successful sign-in; even a new city alone is not proof of compromise. The one-hour `bin()` uses fixed clock-hour buckets, so boundary-spanning bursts need separate review.

### Stage 2: App registration

**Where:** Entra ID → App registrations → All applications, sorted by creation date. **Read:** name, creation date, owner (if visible). **Finding:** `MadHatLabs-BackUp-Sync-Service`, created 2026-07-26. **Link:** timing coincides with Stage 1, but a matching date does not independently prove which user created it. AuditLogs should be reviewed for the creation actor.

### Stage 3: Persistence credential

**Where:** Rogue app → Certificates & secrets → Client secrets. **Read:** description and expiry. **Finding:** **Backup credential**, expiring 2099-12-31. Record the secret **ID**, not the secret **value**, in restricted investigation notes if needed; do not publish credential material.

### Stage 4: Vault role grant

**Where:** `kv-madhat-lab-chap10` → Access control (IAM) → role assignments; exported CSV because the portal displayed no results. **Read:** `RoleDefinitionName`, `Scope`, `ObjectId`. **Correlate:** Enterprise applications → service principal Object ID. **Finding:** `Key Vault Secrets User` assigned to principal `c5403e8b-f903-4785-be52-b0627267184a` at vault scope. This is a **data-plane** grant, not a Microsoft Graph API permission. The `Key Vault Secrets Officer` assignment in the export belonged to a different object ID.

### Stage 5: Storage diagnostic gap

**Where:** Storage accounts → Diagnostic settings. **Read:** account and service-level diagnostics. **Finding:** `stmadhatlegacy` had no diagnostic settings; `stmadhatproddata` had Blob diagnostics enabled. **Interpretation:** a provisioning/governance failure existed before the intrusion; no evidence shows the attacker turning logging off.

### Stage 6: Key Vault secret read

**Where:** Log Analytics workspace `law-madhatlabs-sentinel-cus` → Logs → `AzureDiagnostics`.

```kql
AzureDiagnostics
| where TimeGenerated > ago(180d)
| where ResourceProvider =~ "MICROSOFT.KEYVAULT"
| where OperationName =~ "SecretGet"
| where tostring(identity_claim_appid_g) =~ "58dbc87c-5b75-484a-9042-831feb094a16"
| project TimeGenerated, Resource, OperationName,
          identity_claim_appid_g, ResultType, requestUri_s
| order by TimeGenerated asc
```

**Result:** one successful read of `customer-database-connection-string` from the request URI. **Why simpler KQL misleads:** filtering only on `SecretGet` mixes legitimate portal/application reads with the rogue caller; `SecretList` is not equivalent to retrieving a secret value. Never print the returned secret value in a public report.

### Stage 7: Blob collection

**Where:** `stmadhatlegacy` → Containers. **Read:** `app-logs`, `backups`, `customer-pii-export` (all listed as Private). **Finding:** the PII-labelled container was the target. **Limitation:** absent Blob diagnostics prevent direct verification of the reported download using that source. Cloud PC pivot and transfer are supplied by the case briefing.

### Stage 8: DNS hunt

**Where:** Defender portal → Advanced hunting → `DnsEvents_LAB_CL`. First aggregate by approximate two-label domain, then examine long leftmost labels and sample the hostnames.

```kql
DnsEvents_LAB_CL
| where TimeGenerated > ago(180d)
| extend Domain=extract(@"([^.]+\.[^.]+)$", 1, tolower(Name))
| extend FirstLabel=tostring(split(Name, ".")[0])
| extend LabelLength=strlen(FirstLabel)
| summarize TotalQueries=count(), UniqueHostnames=dcount(Name),
            AverageLabelLength=avg(LabelLength),
            MaximumLabelLength=max(LabelLength),
            LongLabels=countif(LabelLength >= 50),
            TXTQueries=countif(QueryType =~ "TXT")
    by Domain
| order by LongLabels desc
```

```kql
DnsEvents_LAB_CL
| where TimeGenerated > ago(180d)
| extend Domain=extract(@"([^.]+\.[^.]+)$", 1, tolower(Name))
| extend FirstLabel=tostring(split(Name, ".")[0])
| where Domain == "badactor.io" and strlen(FirstLabel) >= 50
| project TimeGenerated, ClientIP, Name, QueryType, LabelLength=strlen(FirstLabel)
| order by TimeGenerated asc
| take 10
```

**Result:** repeated long Base32-like labels under `exfil-c2.badactor.io`, mostly TXT; one sampled A record. **Why simpler KQL misleads:** `microsoft.com` had 1,100 queries but only 16 unique hostnames; `sophosxl.net` had 800/800 unique hostnames with 32-character labels; the suspicious domain had 700/700 and 542 labels ≥50 characters. **Caution:** the two-label extraction is suitable for these lab domains but not a public-suffix-aware parser; entropy was not mathematically calculated, and the source IP in sampled logs must not be assumed to uniquely identify a Cloud PC without additional mapping.

### Stage 9: Containment check

**Where:** Entra ID → Enterprise applications → All applications → rogue service principal → Properties. **Read:** Enabled for users to sign-in = **Disabled** (user-confirmed). This blocks new token issuance but does not by itself delete the app, remove credentials/grants, or prove that all previously issued tokens are expired.

### Stage 10: Case closure

**Where:** `stmadhatproddata` → Containers → `case-closed` → `case-closed.txt`. The user reported obtaining the final lab flag. The flag is intentionally omitted from the public portfolio report.

## 5. Root causes and contributing conditions

1. **Identity protection gap:** Phishing-resistant MFA/passkey proximity enforcement was not required for the compromised user (briefed); anomalous sign-in correlation did not trigger an effective response in time.
2. **Permissive app governance:** `Users can register applications = Yes` and user consent allowed app consent (briefed). The compromised sales identity retained **Application Administrator** after a SaaS rollout (briefed), enabling powerful app management beyond its ongoing business need.
3. **Credential persistence:** An application secret with an expiry in 2099 was permitted, without an effective alert/review.
4. **Over-broad trust of newly created identities:** The rogue service principal received `Key Vault Secrets User` on a production vault, permitting secret-value retrieval.
5. **Storage visibility gap:** The legacy account lacked Blob diagnostic collection; a second similarly named account was monitored, showing inconsistent enforcement.
6. **Trusted-device pivot:** VNet restrictions blocked direct external access, but the briefing says a compromised Cloud PC session allowed access from inside the trusted network.
7. **DNS blind spot:** Outbound DNS activity was collected but not effectively analyzed for unusually long, unique, encoded-looking labels.

## 6. What worked

- **Key Vault AuditEvent logging:** The successful `SecretGet` remained traceable, including the caller app ID and request URI.
- **Storage network restrictions:** Per briefing, direct access from the attacker's external device was denied.
- **NSG/egress proxy:** Per briefing, bulk HTTPS exfiltration from user subnets was blocked.
- **SOC containment:** The rogue enterprise application's sign-in state was found disabled.
- **Cross-source auditability:** Service principal object ID matched the vault role assignment despite limited portal visibility.

## 7. Containment, eradication, and ownership

| Action | Phase | Proposed owner | Verification / completion criterion |
|---|---|---|---|
| Disable rogue service principal | Containment | Entra identity operations / SOC | **Observed Disabled**; check sign-in and token activity after disablement |
| Revoke compromised user sessions and reset credentials | Containment | Identity operations | Session revocation, password reset, sign-in risk remediation recorded; **not verified in lab** |
| Isolate/reimage affected Cloud PC and preserve forensic artifacts | Containment + eradication | Endpoint response / Cloud PC administrators | Endpoint timeline collected, no attacker process/session remains; **not verified** |
| Delete rogue app registration and service principal, including 2099 secret and unauthorized owners | Eradication | Entra application administrators | No corresponding app/SP, credentials, or unauthorized owners remain; **not verified** |
| Remove `Key Vault Secrets User` grant from rogue principal | Eradication | Azure RBAC / Key Vault resource owner | Role assignment absent at vault and inherited scopes; **not verified** |
| Remove stale `Application Administrator` role from compromised user | Eradication | Privileged identity management team | Role absent or time-bound with approved PIM eligibility; **not verified** |
| Rotate exposed storage connection string/account keys and review SAS tokens | Eradication | Storage platform owner | Old credentials unusable; dependent services updated; **not verified** |
| Assess PII exposure, notification duties, and affected records | Recovery | Privacy/legal + incident commander | Impact scope, regulatory decision, and notifications documented; **not verified** |

**Do not equate disabling a service principal with full eradication.** Residual objects and potentially issued tokens require separate review.

## 8. Prevention and hardening plan

| Priority | Control change | Owner | Validation |
|---|---|---|---|
| P0 | Require phishing-resistant MFA for privileged and high-risk access using Conditional Access; block high-risk sign-ins and review session/token protection | Identity security | Policy coverage and sign-in test cases |
| P0 | Restrict app registration to approved creators; restrict user consent and require admin-consent workflow | Entra governance | User settings and consent policy audit |
| P0 | Remove permanent Application Administrator assignments; use PIM just-in-time activation and quarterly access reviews | Identity governance | Access review/PIM evidence |
| P0 | Rotate affected storage credentials and remove unauthorized Key Vault roles | Cloud platform | RBAC diff and credential invalidation tests |
| P1 | Azure Policy initiative to deploy/audit Blob diagnostic settings on **every** storage account and route to monitored Log Analytics workspace | Azure platform / SOC engineering | 100% applicable-account compliance; test Blob read event ingestion |
| P1 | Centralize DNS resolver logs and detect tunneling-like label patterns with tuned allowlists | Network security / SOC engineering | Detection test and false-positive review |
| P1 | Enforce short app credential lifetimes, credential inventory, owner attestations, and alerts on new secrets | Entra application governance | Credential expiration report and test event |
| P1 | Constrain Cloud PC sessions and storage access with device posture, least privilege, and data exfiltration controls | Endpoint / network / storage teams | Conditional Access and network policy tests |

## 9. Three proposed Microsoft Sentinel detections (specifications only)

> **Not deployed.** The queries below target standard production table names, not the lab's `_LAB_CL` tables. Adapt column names and audit payload shape to the tenant, validate ingestion, and tune thresholds before enabling automated response. Windows and thresholds are initial proposals, not observed environment baselines.

### Detection 1: Same-IP sign-in failure burst followed by success

**Source:** `SigninLogs` | **Run:** every 15 minutes | **Lookback:** 2 hours | **Threshold:** ≥30 failures from one UPN/IP within one fixed hour and ≥1 success from same UPN/IP in the following 60 minutes | **Severity:** High | **Entity mapping:** Account=`UserPrincipalName`, IP=`IPAddress`. **Expected false positives:** load tests, misconfigured clients, password spray simulations, proxy/NAT sharing. New-country enrichment should compare per-user historical country baseline; the query below prioritizes the stronger same-IP sequence.

```kql
let L = SigninLogs
| where TimeGenerated > ago(2h)
| extend ResultCode=tostring(ResultType);
let Bursts = L
| where ResultCode != "0"
| summarize Failures=count(), FirstFailure=min(TimeGenerated), LastFailure=max(TimeGenerated)
  by UserPrincipalName, IPAddress, Hour=bin(TimeGenerated, 1h)
| where Failures >= 30;
Bursts
| join kind=inner (
  L | where ResultCode == "0"
  | project UserPrincipalName, IPAddress, SuccessTime=TimeGenerated,
            LocationDetails, ConditionalAccessStatus
) on UserPrincipalName, IPAddress
| where SuccessTime between (FirstFailure .. LastFailure + 1h)
| summarize arg_min(SuccessTime, *) by UserPrincipalName, IPAddress, Hour
| project TimeGenerated=SuccessTime, UserPrincipalName, IPAddress,
          Failures, FirstFailure, LastFailure, LocationDetails, ConditionalAccessStatus
```

**Response:** Triage sign-in details, risk, device, token and location context; consider revocation/disablement only after corroboration. **Validation:** replay synthetic burst + success, and compare against normal authentication noise.

### Detection 2: First-time application read of Key Vault secret value

**Source:** `AzureDiagnostics` | **Run:** every 15 minutes | **Lookback:** 14 days (13-day baseline + last 1 day candidate) | **Threshold:** ≥1 successful `SecretGet` by an app/vault pair absent from baseline | **Severity:** High for sensitive vaults, Medium otherwise | **Entity mapping:** CloudApplication=`AppId` as custom detail (map application entity where supported); AzureResource=`ResourceId`; IP=`CallerIPAddress`. **Expected false positives:** new deployments, rotated application IDs, first-run workloads, legitimate break-glass tooling. Validate Key Vault `AuditEvent` ingestion and outcome fields.

```kql
let V = AzureDiagnostics
| where TimeGenerated > ago(14d)
| where ResourceProvider =~ "MICROSOFT.KEYVAULT"
| where OperationName =~ "SecretGet"
| extend AppId=tostring(column_ifexists("identity_claim_appid_g", "")),
         Vault=tostring(ResourceId),
         Result=tostring(ResultType),
         CallerIP=tostring(CallerIPAddress)
| where isnotempty(AppId) and Result =~ "Success";
let Baseline = V
| where TimeGenerated < ago(1d)
| summarize by AppId, Vault;
V
| where TimeGenerated >= ago(1d)
| join kind=leftanti Baseline on AppId, Vault
| summarize Reads=count(), FirstSeen=min(TimeGenerated),
            LastSeen=max(TimeGenerated), SampleURI=take_any(requestUri_s),
            CallerIP=take_any(CallerIP)
    by AppId, Vault
| project TimeGenerated=LastSeen, AppId, Vault, CallerIP, Reads, FirstSeen, SampleURI
```

**Response:** Confirm service principal, grant origin, approved application owner, secret sensitivity, and recent role changes. **Validation:** authorized new app read and rogue test app read; tune allowlists by vault/application.

### Detection 3: Repeated long encoded-looking DNS labels

**Source:** `DnsEvents` | **Run:** every 15 minutes | **Lookback:** 1 hour | **Threshold:** ≥50 queries per client/domain in an hour with first label ≥50 characters, ≥40 unique full hostnames, and predominantly Base32-like first labels | **Severity:** High | **Entity mapping:** IP=`ClientIP`; DNS domain=`Domain` as custom detail; Host=`Computer` if available. **Expected false positives:** antivirus reputation lookups, telemetry, CDN, DNS security products, legitimate encoded hostnames. This is a heuristic, not a mathematical entropy calculation.

```kql
DnsEvents
| where TimeGenerated > ago(1h)
| extend Qname=tolower(tostring(Name))
| extend Domain=extract(@"([^.]+\.[^.]+)$", 1, Qname),
         FirstLabel=tostring(split(Qname, ".")[0])
| where isnotempty(Domain) and strlen(FirstLabel) >= 50
| where FirstLabel matches regex @"^[a-z2-7]{50,63}$"
| summarize Queries=count(), UniqueHostnames=dcount(Qname),
            FirstSeen=min(TimeGenerated), LastSeen=max(TimeGenerated),
            SampleName=take_any(Qname), TXTCount=countif(QueryType =~ "TXT")
    by ClientIP, Computer, Domain, bin(TimeGenerated, 1h)
| where Queries >= 50 and UniqueHostnames >= 40
| project TimeGenerated=LastSeen, ClientIP, Computer, Domain,
          Queries, UniqueHostnames, TXTCount, FirstSeen, SampleName
```

**Response:** Review DNS query content and cadence, resolver/endpoint mapping, allowlists, and outbound DNS controls. **Validation:** test synthetic Base32-like tunnel events and legitimate reputation traffic. **Caveat:** `DnsEvents` is not universal in every Sentinel workspace; verify connector/schema availability. The two-label domain extraction must be replaced with public-suffix-aware logic in production.

## 10. MITRE ATT&CK mapping

| Stage | Tactic | Technique | Reason / qualification |
|---|---|---|---|
| 1 Entry | Initial Access | [T1078.004 Valid Accounts: Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) | Compromised cloud user identity used for sign-in; phishing delivery itself is from the briefing. |
| 2 Foothold | Persistence | [T1136.003 Create Account: Cloud Account](https://attack.mitre.org/techniques/T1136/003/) **candidate** | Rogue tenant application/service principal was created; classify as a cloud identity foothold and verify creation audit actor. |
| 3 Persist | Persistence | [T1098.001 Account Manipulation: Additional Cloud Credentials](https://attack.mitre.org/techniques/T1098/001/) | Long-lived application client secret added. |
| 4 Escalate | Privilege Escalation | [T1098.003 Account Manipulation: Additional Cloud Roles](https://attack.mitre.org/techniques/T1098/003/) | Vault data-plane RBAC role assigned to adversary-controlled service principal. |
| 5 Evade | Environmental control gap | **No technique assigned** | The attacker did **not** disable logging; the legacy storage account never had diagnostics configured. |
| 6 Credential access | Credential Access | [T1555.006 Credentials from Password Stores: Cloud Secrets Management Stores](https://attack.mitre.org/techniques/T1555/006/) | Rogue app successfully requested a Key Vault secret value. |
| 7 Collect | Collection | **Technique ID intentionally omitted per lab instructions** | Customer PII container identified; actual download described by briefing, not Blob audit. |
| 8 Exfil | Exfiltration | [T1048.003 Exfiltration Over Alternative Protocol: Unencrypted Non-C2 Protocol](https://attack.mitre.org/techniques/T1048/003/) | DNS queries carried encoded-looking data in hostname labels. DNS as a C2 channel could additionally be mapped to [T1071.004](https://attack.mitre.org/techniques/T1071/004/) if separately evidenced. |
| 9 Contain | Incident response | **N/A** | SOC disabled service principal; not an attacker action. |
| 10 Report | Incident response | **N/A** | Case closure and analyst report; not an attacker action. |

> MITRE mapping is analytical, not an additional lab flag. Stage 2 mapping is a candidate because an app registration and service principal do not behave exactly like a human cloud user account; avoid claiming a confirmed ATT&CK technique without reviewing the Entra audit event.

## 11. Lessons learned

1. **Identity correlation beats single metrics.** Failure counts and anomalous travel are noisy; the same-IP, same-hour burst followed by success was more probative.
2. **A persistent cloud identity can outlive the phished user's password.** The app, 2099 client secret, and vault RBAC assignment required separate containment and eradication work. Cross-checking principal object IDs was crucial.
3. **Logging consistency matters as much as perimeter controls.** Vault logs enabled attribution, while absent Blob diagnostics forced reliance on configuration and briefing; DNS monitoring could have caught an exfiltration path that bulk HTTPS restrictions missed.

## 12. Evidence index for GitHub

Place files with the exact names below under `screenshots/`. The linked evidence is part of the analyst's lab record, not embedded secret material.

| Stage | Evidence filename(s) |
|---|---|
| 1 | [stage_1.shcema.png](/images/lab10/stage_1.shcema.png), [stage_1.2.schema.png](/images/lab10/stage_1.2.schema.png), [stage1.3.query.png](/images/lab10/stage1.3.query.png), [stage_1.4.query.png](/images/lab10/stage_1.4.query.png), [stage_1.5.query.png](/images/lab10/stage_1.5.query.png), [stage_1.6.query.png](/images/lab10/stage_1.6.query.png), [stage_1.7.query.png](/images/lab10/stage_1.7.query.png), [stage_1.8.quey.png](/images/lab10/stage_1.8.quey.png), [stage1.9.png](/images/lab10/stage1.9.png), [stage_1.10.query.png](/images/lab10/stage_1.10.query.png), [stage1.11.query.png](/images/lab10/stage1.11.query.png) |
| 2 | [stage_2.png](/images/lab10/stage_2.png) |
| 3 | [stage_3.png](/images/lab10/stage_3.png) |
| 4 | [stage_4.png](/images/lab10/stage_4.png), [stage_4.1.png](/images/lab10/stage_4.1.png), [image.png](/images/lab10/image.png) |
| 5 | [stage_5.png](/images/lab10/stage_5.png), [stage_5.1.png](/images/lab10/stage_5.1.png) |
| 6 | [stage_6.png](/images/lab10/stage_6.png) |
| 7 | [stage_7.png](/images/lab10/stage_7.png) |
| 8 | [stage_8.png](/images/lab10/stage_8.query.png), [stage_8.1.query.png](/images/lab10/stage_8.1.query.png), [stage_8.2.query.png](/images/lab10/stage_8.2.query.png), [stage_8.3.query.png](/images/lab10/stage_8.3.query.png) |
| 9 | [stage_9.png](/images/lab10/stage_9.png) |
| 10 | [stage_10.png](/images/lab10/stage_10.png) |

### External references

- [MITRE ATT&CK Enterprise techniques](https://attack.mitre.org/)
- [Azure Key Vault RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
- [Azure Key Vault logging](https://learn.microsoft.com/en-us/azure/key-vault/general/logging)
- [KQL common tasks for Microsoft Sentinel](https://learn.microsoft.com/en-us/kusto/query/tutorials/common-tasks-microsoft-sentinel)

## 13. Portfolio / resume line

> Reconstructed a ten-stage cloud breach in an Azure lab, from a phished sign-in to DNS-tunneled data exfiltration, using KQL across sign-in, Key Vault, and DNS telemetry plus Entra ID and Azure RBAC audits. Wrote the after-action report with root causes, a containment and eradication plan, and three new detection specs. [Project Link]

**Publication checklist:** Replace `[Project Link]`; upload screenshots under `screenshots/`; review and redact tenant IDs, identifiers, secret IDs, personal data, and any sensitive URLs as appropriate; confirm Markdown and Mermaid rendering; keep all findings clearly labeled **lab work**.
