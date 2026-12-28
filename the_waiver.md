# Defender for Cloud Post-Incident Review: The Waiver

> **Portfolio lab investigation | Mad Hat Labs, Week 9**  
> **Environment:** Azure resource group `rg-madhatlabs-prod-cus`  
> **Scope:** Read-only investigation. Findings describe a simulated training environment, not a production incident.  
> **Evidence:** Portal screenshots captured during the lab; screenshots are included in the accompanying `screenshots/` folder. Redact identifiers before public publication.

## 1. Executive summary

A malicious blob, `invoice-scan-0725.pdf`, was found in Azure Storage account `stmadhatlabspublic21720` after an upload reportedly made using a leaked SAS token. Microsoft Defender for Storage classified the blob as **Malicious**, generated the alert **Malicious blob uploaded to storage account**, and the alert appeared in Microsoft Defender's unified incident queue as **Incident 19**, severity **High**. The upload authorization weakness was the leaked SAS token; a separate public-access exposure remained unremediated because the relevant Defender for Cloud recommendation was subject to an indefinite risk-accepted waiver named `PublicIntakeWaiver`.

## 2. Investigation scope and evidence

| Stop | Check performed | Finding | Evidence |
|---|---|---|---|
| 1. Coverage | Reviewed five storage accounts in `rg-madhatlabs-prod-cus`, then ran a resource-group-scoped Azure Resource Graph query | Four accounts were covered; `stmadhatlabsarchive21728` had Defender for Storage disabled. The query returned one account without a matching enabled setting. | Figures 1–3 |
| 2. Detection | Inspected Defender for Cloud security alert and blob index tags | `invoice-scan-0725.pdf` on `stmadhatlabspublic21720`; malware scan result **Malicious**. The evidence does not establish automatic quarantine or deletion. | Figures 4–7 |
| 3. Recommendation | Expanded recommendation filters, then opened **Storage account public access should be disallowed** | Public-access posture finding; MITRE ATT&CK mapping: **Initial Access**, **Exploit Public-Facing Application (T1190)**. This is a risk mapping, not proof T1190 occurred. | Figures 8–9 |
| 4. Waiver | Inspected Azure Policy exemption | `PublicIntakeWaiver`, category **Waiver**, scoped to `stmadhatlabspublic21720`, **does not expire**; description: `I secured it. - Carl`. | Figures 10–11 |
| 5. Unified queue | Opened Microsoft Defender incident | **Incident 19**, **High**, **Malicious blob uploaded to storage account**, source **Microsoft Defender for Cloud**. | Figures 12–13 |

## 3. Timeline and cause-and-effect chain

> The sequence below distinguishes the case narrative from directly observed configuration and alert evidence. The screenshots do not establish the exact date the waiver was created or when the SAS was leaked.

1. **[Configuration / decision]** Storage account `stmadhatlabspublic21720` permitted public blob access.
2. **[Control]** Defender for Cloud posture management identified **Storage account public access should be disallowed**.
3. **[Decision]** A scoped Azure Policy exemption, `PublicIntakeWaiver`, accepted the risk without an expiration date. The recommendation became less visible in normal tracking; the setting itself was not remediated.
4. **[Attacker action, per case narrative]** A leaked SAS token was used to upload `invoice-scan-0725.pdf`. Public anonymous blob access is not itself write authorization.
5. **[Control]** Defender for Storage scanned the blob and marked its index-tag verdict **Malicious**.
6. **[Control]** Defender for Cloud raised **Malicious blob uploaded to storage account**.
7. **[Control]** The alert appeared in the unified Defender incident queue as Incident 19, with service source **Microsoft Defender for Cloud**.

**Recorded timestamps:** Blob upload **2026-07-25 21:41:54 UTC**; malware scanning **2026-11-27 21:15:14 UTC**. The substantial interval should be validated against storage and scan telemetry before interpreting scan latency or reconstructing a precise attacker timeline.

## 4. What worked

- **Resource-level coverage visibility:** The portal and Azure Resource Graph exposed the separate unprotected archive account.
- **Malware detection:** Defender for Storage produced a malicious verdict and stamped it onto the blob's index tags.
- **Alerting and escalation visibility:** The security alert was visible in Defender for Cloud and in the unified Defender incident queue.
- **Posture identification:** Defender for Cloud had identified the public-access weakness before the alert, according to the case narrative.

These successful controls did **not** establish that the blob was automatically removed or that the leaked credential was revoked.

## 5. Root cause

**Direct upload mechanism:** The lab case states that a leaked **Shared Access Signature (SAS)** token allowed the malicious upload. The token's exact permissions, source of leakage, and signer were not independently established in the screenshots.

**Why the posture warning did not receive normal attention:** The public-access recommendation was exempted using a **risk-accepted waiver** with no expiration date. The exemption affected recommendation evaluation and visibility, but did not fix public access or revoke the SAS token. The waiver should not be represented as the technical mechanism that granted write access.

## 6. Contributing factors

- Public blob access increased the storage account's exposure, although it did not grant anonymous upload rights.
- A leaked SAS token reportedly provided upload authorization.
- The waiver was open-ended and lacked an automatic review deadline.
- The exemption description asserted that the account was secured without documenting an independently verified compensating control in the evidence reviewed.
- Filtering hid or deprioritized the exempted posture recommendation during routine review.

## 7. Other finding: separate coverage gap

Of the five storage accounts in `rg-madhatlabs-prod-cus`, `stmadhatlabsarchive21728` was not protected by Defender for Storage. **This did not cause the investigated incident on `stmadhatlabspublic21720`.** It represents a separate detection gap: a malicious upload to the archive account would not receive Defender for Storage malware scanning and associated alerts unless protection were enabled. Other Azure security controls may still exist.

## 8. Corrective actions and owners

| Priority | Action | Proposed owner | Completion evidence |
|---|---|---|---|
| Critical | Identify and revoke the leaked SAS; if signed with an account key, rotate the signing account key after assessing dependencies. Review SAS scope and lifetime. | Storage Platform Engineer / IAM Engineer | Old SAS fails authorization; new scoped access validated; dependent services checked. |
| Critical | Contain the malicious blob safely: restrict access, preserve forensic evidence, quarantine or remove under incident-response procedure. | SOC Incident Responder / Storage Owner | Containment record and verified blob disposition. |
| High | Disallow public blob access on `stmadhatlabspublic21720` after checking legitimate workloads. | Cloud Security Engineer / Application Owner | Storage configuration verified and access tests pass. |
| High | Remove or re-evaluate `PublicIntakeWaiver`; require documented justification, approver, owner, and expiration for every risk acceptance. | Security Governance / Policy Owner | Exemption inventory, expiration dates, and scheduled review records. |
| High | Enable Defender for Storage on `stmadhatlabsarchive21728`; enforce onboarding checks for newly created accounts. | Cloud Platform / Security Engineering | Resource-level status verified and recurring Resource Graph coverage report. |
| Medium | Review diagnostic logs for the upload identity, SAS use, and subsequent blob access; confirm alert-to-incident handling. | SOC / Cloud Incident Response | Investigation record with corroborated timestamps and access events. |

## 9. CSPM versus CWPP

**Cloud Security Posture Management (CSPM)** continuously examines cloud configurations and recommends changes to reduce exposure before incidents occur. **Cloud Workload Protection Platform (CWPP)** capabilities focus on detecting and protecting against threats affecting running cloud workloads and services; in this case, Defender for Storage's malware scanning provided the detection-side evidence. The case demonstrates why both matter: posture management identified public access as a weakness, while malware scanning identified a malicious object after it arrived. Neither capability alone replaces credential security, exception governance, or incident containment.

## 10. Exemptions and MITRE ATT&CK interpretation

- **Mitigated:** A finding is addressed through another control, with supporting evidence that the risk is appropriately reduced.
- **Waiver / risk accepted:** The organization accepts a remaining risk rather than remediating the recommended configuration. An exemption without an expiration date can persist beyond its original business justification and avoid routine reconsideration.
- **MITRE mapping:** The recommendation maps to **Initial Access / Exploit Public-Facing Application (T1190)**. This connects posture weaknesses with known adversary behaviors to help prioritize fixes; it **does not** establish that the observed SAS-based upload used T1190. The unified incident view need not show the recommendation's mapping, because an incident alert and a posture recommendation are distinct records.

## 11. Evidence gallery

### Stop 1: Coverage

**Figure 1.** Five storage accounts in the resource group.  
![Five storage accounts](screenshots/01-resource-group.png)

**Figure 2.** Defender configuration for the archive account.  
![Defender configuration](screenshots/02-coverage-disabled.png)

**Figure 3.** Scoped Azure Resource Graph query returned one account.  
![Resource Graph output](screenshots/03-resource-graph.png)

### Stop 2: Detection

**Figure 4.** Defender for Cloud security alerts.  
![Security alerts](screenshots/04-security-alerts.png)

**Figure 5.** Malware alert details and affected resource.  
![Alert details](screenshots/05-alert-details.png)

**Figure 6.** Alert timestamps and investigation guidance.  
![Remediation guidance](screenshots/06-alert-remediation.png)

**Figure 7.** Blob properties and malware scan index tag.  
![Blob verdict](screenshots/07-blob-verdict.png)

### Stop 3: Recommendation

**Figure 8.** Recommendation filters adjusted to expose findings.  
![Recommendation filters](screenshots/08-recommendations-filter.png)

**Figure 9.** Public-access recommendation and MITRE mapping.  
![Recommendation and MITRE](screenshots/09-recommendation-mitre.png)

### Stop 4: Waiver

**Figure 10.** Exemptions inventory.  
![Exemptions inventory](screenshots/10-exemptions-list.png)

**Figure 11.** `PublicIntakeWaiver` exemption details.  
![Waiver details](screenshots/11-waiver-details.png)

### Stop 5: Unified queue

**Figure 12.** Defender unified incident queue.  
![Unified queue](screenshots/12-unified-queue.png)

**Figure 13.** Incident 19 details.  
![Incident details](screenshots/13-unified-incident.png)

## 12. Portfolio and publication notes

**Suggested resume line (lab work):** Investigated a Defender for Storage malware alert in an Azure lab; audited protection across five storage accounts using the portal and Resource Graph, confirmed the malicious blob verdict, traced a public-access recommendation to an indefinite risk-accepted Azure Policy exemption, and documented incident-response and coverage-remediation actions. **[Project Link]**

**Before publishing:** Redact subscription IDs, tenant details, account identifiers if required by lab rules, user email addresses, and any other environment-specific identifiers from screenshots. The exemption screenshot includes a creator address and a description naming an individual; redact those before posting publicly. Do not publish SAS tokens or secrets. This review documents findings and proposed remediation, **not** completed production changes.
