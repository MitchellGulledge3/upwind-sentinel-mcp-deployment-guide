# 6. Tool reference — deep dive

This is the canonical reference for the six Upwind MCP tools. Read it once to understand what each tool does, why it exists, and when the LLM should pick it.

The same descriptions are pasted into the `Description` field when you deploy each tool — the LLM reads them to route prompts.

---

## 1. `Upwind_Cloud_Risk_Posture_Summary`

### Purpose
The executive 30-second snapshot. One call returns total assets, critical/high risk counts, internet-facing %, sensitive-data %, EDR coverage gaps, and a breakdown by cloud provider.

### When the LLM picks it
- "What's my cloud risk?"
- "Give me a board-deck summary."
- "How exposed are we?"
- "Show me overall posture."
- Any time the user wants a starting point with no specific filter.

### What it computes
| Metric | Why it matters |
|---|---|
| Total assets per cloud | Scope of the conversation |
| Critical / High risk counts | Top of the action list |
| Internet-facing count | Outside-attacker blast radius |
| Sensitive-data at rest / in transit | Breach impact |
| Unprotected by any EDR | The silent emergency — assets with no telemetry |
| Defender for Cloud / CrowdStrike coverage % | Where coverage is and isn't |
| Avg risk scores (network, vuln, privilege) | Severity baseline by category |
| Top regions and categories | Where to dig next |

### The KQL (highlights)
- Source table: `UpwindLogsAssets_CL`
- Window: last 7 days
- Risk objects (dynamic columns) parsed via `tostring(network_risk.level)` etc.
- Grouped `by cloud_provider`, sorted by asset count

### Output shape (sample)
```
Upwind cloud risk posture: 4,217 assets across AWS + Azure + GCP.
- Critical risk: 184 | High risk: 612
- Internet-facing: 947 (22.5%)
- Holding sensitive data at rest: 723 | in transit: 411
- Unprotected by any EDR/CWPP: 89 (CRITICAL)
- Defender for Cloud covers 2,841 (67.4%) | CrowdStrike covers 1,287 (30.5%)
- Worst region: aws/us-east-1 (1,089 assets, 73 critical-risk)
```

### Common follow-ups it sets up
- "Show me the internet-facing critical ones" → tool #2
- "Where's my sensitive data?" → tool #3
- "What detections are firing?" → tool #6

---

## 2. `Upwind_Internet_Facing_Critical_Risk`

### Purpose
The public-internet blast radius — every asset that is BOTH externally exposed AND carrying critical/high risk (network OR vulnerability OR detection).

### When the LLM picks it
- "What can an attacker see?"
- "Internet-facing critical assets"
- "Public exposure"
- "Patch-this-week list"
- "Pen-test prep"
- "Blast radius"

### What it computes
| Metric | Why it matters |
|---|---|
| Exposed-asset count per account/region | Where the risk concentrates |
| Critical network / vuln / detection counts | Which risk dimension is worst |
| Combined risk score (sum of 3 dimensions) | Single sortable severity number |
| Unprotected count | Public + blind = worst case |
| Example resource names | Lets the analyst go straight to the asset |
| Example public IPs and resource types | Pivots to network / asset DB |

### The KQL (highlights)
- Filters to `array_length(public_ip_addresses) > 0`
- Filters to any risk dimension in `("Critical","High")`
- Computes `CombinedRiskScore = NetRiskScore + VulnRiskScore + DetectRiskScore`
- Groups by `cloud_provider, region, cloud_account_id`

### Output shape (sample)
```
Internet-facing critical risk: 213 exposed assets with critical or high risk.
- aws/us-east-1/acct-prd-001: 47 exposed assets, max combined risk score 271/300
    • prd-api-gateway-01 (EC2): Critical net + CVE-2024-3094, no Defender
    • prd-jenkins-controller (EC2): Log4Shell unpatched, public 0.0.0.0/0 on 8080
    • s3-customer-exports-prd: Public bucket, contains PII
- 26 of these 213 are unprotected by ANY agent
```

### Common follow-ups it sets up
- "Which of these have sensitive data?" → tool #3
- "Which have KEV CVEs?" → tool #5
- "Is there a detection on prd-jenkins-controller?" → tool #6

---

## 3. `Upwind_Sensitive_Data_Exposure`

### Purpose
Crosses Upwind's data classification with risk posture and exposure. Tiers the population into three escalating urgency levels.

### When the LLM picks it
- "Where is sensitive data?"
- "PII / PCI / PHI exposure"
- "GDPR / HIPAA / PCI reporting"
- "DLP triage"
- "What's my compliance risk?"
- "Data breach surface"

### What it computes
| Metric | Why it matters |
|---|---|
| Total sensitive-data assets | Scope of the regulated footprint |
| Sensitive + critical/high risk | Urgent list |
| Sensitive + internet-facing | Very urgent list |
| Sensitive + unprotected by EDR | **Tier-0 emergency** — sensitive + blind |
| PII / PCI / PHI / Secrets counts | Compliance category breakdown |
| Max vuln score on sensitive asset | Worst single-asset risk |
| Example assets and sensitive types | Named pivot targets |

### The KQL (highlights)
- Filters where `HasSensitiveAtRest OR HasSensitiveInTransit`
- Parses sensitive types from `sensitive_data_at_rest.types` and `sensitive_data_in_transit.types`
- Groups by `cloud_provider, region`

### Output shape (sample)
```
Sensitive data exposure: 1,134 assets hold sensitive data.
- Sensitive AND critical/high risk: 287 (the urgent list)
- Sensitive AND internet-facing: 142 (the very urgent list)
- Sensitive AND unprotected by EDR: 41 (Tier-0 emergency)
- PII 612 | PCI 218 | PHI 134 | Secrets 71
- Worst case: s3-payments-archive-prd — PCI + PII + public + no Defender + KEV
```

### Common follow-ups
- "Break down PCI by account" → re-run with filter
- "Show me the Tier-0 list" → cross-reference with #2 or #6
- "Restrict access on the worst-case asset" → action handoff

---

## 4. `Upwind_High_Privilege_Risk_Hunt`

### Purpose
IAM blast-radius hotspots. Finds critically and highly privileged cloud identities — service accounts, cross-account roles, admin policies — and computes a blast factor.

### When the LLM picks it
- "IAM risk"
- "Overprivileged accounts"
- "Keys to the kingdom"
- "Zero-trust gap analysis"
- "Identity audit"
- "AssumeRole / PassRole abuse"
- "Owner subscription assignments"

### What it computes
| Metric | Why it matters |
|---|---|
| Critical privilege count | Worst overprivilege cases |
| High privilege count | Secondary list |
| **Critically privileged AND internet-facing** | The worst quadrant — public reach + cloud control |
| Also vulnerable | Privilege + CVE = pre-built attack chain |
| Also network-risky | Privilege + exposure |
| Blast factor (1–4) | Composite single-number severity |
| Example reasons (AdministratorAccess, iam:PassRole *, sts:AssumeRole *) | The specific bad pattern |

### The KQL (highlights)
- Filters `PrivRiskLvl in ("Critical","High")`
- Computes `BlastFactor` via `case()`:
  - 4 = critical priv + public
  - 3 = high priv + public
  - 2 = critical priv (private)
  - 1 = high priv (private)
- Groups by `cloud_provider, cloud_account_id, region`

### Output shape (sample)
```
High-privilege risk: 318 cloud assets with critical or high IAM blast radius.
- Critical: 94 | High: 224
- Critically-privileged AND internet-facing: 31 (worst category)
- aws/acct-prd-001: 41 (incl. ec2-role-prd-ci with iam:* and s3:* across accounts)
- Common reasons: AdministratorAccess, iam:PassRole *, sts:AssumeRole *
- Max blast factor: 4
```

### Common follow-ups
- "Scope-reduce the 31 worst" → action handoff to cloud-sec
- "Which roles have CVEs underneath?" → cross with tool #5
- "Add Conditional Access guardrails" → policy action

---

## 5. `Upwind_Vulnerability_Hotspots`

### Purpose
CVE prioritization across the entire estate. Critically, surfaces **CISA KEV-affected** assets — the ones with proven in-the-wild exploitation — separately from the noise.

### When the LLM picks it
- "Vulnerabilities" / "CVEs"
- "Log4Shell / Spring4Shell / OpenSSL / xz"
- "Patch planning"
- "KEV exposure"
- "What should I patch first?"
- "Vulnerable technologies"

### What it computes
| Metric | Why it matters |
|---|---|
| Vulnerable asset count | Scope |
| Critical / High counts | Severity baseline |
| **KEV-affected count** | Proven exploitation in the wild |
| **KEV + internet-facing count** | The patch-tonight list |
| Total CVEs | Volume metric for reporting |
| Max CVEs on one asset | Identifies decommission candidates (e.g., 312 CVEs = stop patching, start replacing) |
| Top vulnerable technologies | Where to focus tooling investment |
| Avg vuln score | Severity baseline |

### The KQL (highlights)
- Reads `vulnerability_risk.cve_count` and `vulnerability_risk.has_kev`
- Filters where any vulnerability risk is present
- Groups by `cloud_provider, region, cloud_account_id`
- Aggregates `make_set(technologies, 20)` for the tech rollup

### Output shape (sample)
```
Vulnerability hotspots: 782 vulnerable assets, 4,891 unique CVEs.
- KEV-affected: 156 | KEV + internet-facing: 47 (patch-tonight list)
- Max CVEs on one asset: 312 (legacy-jenkins-prd, EOL OS)
- Top tech: Apache Log4j, OpenSSL, Spring, NGINX, Tomcat
```

### Common follow-ups
- "Send the 47 KEV-public list to platform team" → ticket handoff
- "Is legacy-jenkins-prd internet-facing?" → cross with #2
- "Does it have a detection?" → cross with #6

---

## 6. `Upwind_Detection_Risk_Triage`

### Purpose
Runtime detections tiered by **business impact**, not raw severity. A critical detection on a backup VM is not the same as a critical detection on the customer-PII bucket — this tool encodes that.

### When the LLM picks it
- "Active threats / detections / alerts"
- "Triage"
- "MITRE coverage"
- "Should I engage IR?"
- "Daily SOC standup"
- "Runtime alerts"

### What it computes
| Metric | Why it matters |
|---|---|
| **Tier-1 Containment count** | Critical detection on sensitive OR public asset → engage IR now |
| **Tier-2 Investigate count** | Critical (private) or high (on public/sensitive) → analyst follow-up |
| **Tier-3 Watchlist count** | Lower severity — monitor but don't escalate |
| Detections on sensitive assets | Compliance overlap |
| Detections on internet-facing | Outside-attacker overlap |
| Top MITRE tactics + techniques | Pattern recognition (Cred Access, Exfil, Persistence) |
| Top detection rules | Most-active threat patterns |
| Max detection score | Worst single detection |

### The Tier logic (the meat of this tool)
```kql
| extend Severity = case(
    DetectRiskLvl == "Critical" and HasSensitive, "Tier-1 Containment",
    DetectRiskLvl == "Critical" and HasPublicIp, "Tier-1 Containment",
    DetectRiskLvl == "Critical", "Tier-2 Investigate",
    DetectRiskLvl == "High" and (HasPublicIp or HasSensitive), "Tier-2 Investigate",
    "Tier-3 Watchlist"
  )
```

This is the business-impact codification. Tune the thresholds if your SOC uses different terminology — the LLM doesn't care what you call the tiers.

### Output shape (sample)
```
Detection-risk triage: 421 active detections.
- Tier-1 Containment: 38 — ENGAGE INCIDENT RESPONSE
- Tier-2 Investigate: 142 | Tier-3 Watchlist: 241
- On sensitive assets: 87 | On internet-facing: 134
- Top tactics: Credential Access, Exfiltration, Persistence
- Top rules: 'Suspicious AssumeRole from new ASN', 'Outbound to known C2 IP',
  'Container privilege escalation', 'Mass S3 enumeration'
```

### Common follow-ups
- "Isolate the Tier-1 assets via Defender XDR" → action handoff
- "Open IR ticket for the top detection" → workflow handoff
- "Is the affected asset recoverable?" → cross with Rubrik / backup tools

---

## How the tools compose

The real value isn't any single tool — it's the **chains** they enable:

```
Posture  →  Internet  →  Sensitive  →  Detections
(scope)     (where)      (impact)      (urgency)
```

A typical analyst session walks left-to-right in 3–5 prompts. Examples:

| Workflow | Tools in order |
|---|---|
| "Daily SOC standup" | 1 → 6 → 4 |
| "Patch-week prep" | 1 → 5 → 2 |
| "Compliance audit" | 3 → 2 → 4 |
| "IR engagement" | 6 → 2 → 3 |
| "Board-meeting brief" | 1 (only) |

Train your team on these chains, not on individual tools.

---

## Customization tips

| Want to… | How |
|---|---|
| Change the time window | Edit `ago(7d)` in each KQL — the tool re-validates and saves in 30 seconds |
| Add a CMDB-asset-tag filter | Add `| where tags has "production"` after the table reference |
| Promote your own severity tiers | Edit the `case()` logic in tool #6 |
| Add a new KEV definition (specific tech) | Add `| where technologies has "Apache"` style filters |
| Localize narratives | Tool descriptions are free-text; rewrite in the language your team works in |

---

→ Next: [Troubleshooting](07-troubleshooting.md)
