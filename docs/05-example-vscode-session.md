# 5. Example VS Code session — full transcript

This is what the deployed tools look like in action. The numbers are from a real tenant with the Upwind connector running (4,217 assets, ~7-day window).

The format mirrors what you'll see in VS Code's Copilot Chat panel.

---

## Session 1 — "Where's my biggest cloud risk right now?"

### 👤 You

```
What's my Upwind cloud risk posture across all clouds right now?
```

### 🤖 Copilot (Agent mode)

```
I'll call the Upwind cloud risk posture summary tool to get the
executive view across AWS, Azure, and GCP.
```

**Tool call:**

```
🔧 Calling: Upwind_Cloud_Risk_Posture_Summary
   Parameters: (none)
   ⏱  Running KQL against UpwindLogsAssets_CL (last 7d)…
   ✓ Returned 3 rows · 0.34s
```

**Tool result:**

```
Upwind cloud risk posture: 4,217 assets across AWS + Azure + GCP.
- Critical risk: 184 | High risk: 612
- Internet-facing: 947 (22.5%)
- Holding sensitive data at rest: 723 | in transit: 411
- Unprotected by any EDR/CWPP: 89 (CRITICAL — no Defender, no CrowdStrike, no agent)
- Defender for Cloud covers 2,841 (67.4%) | CrowdStrike covers 1,287 (30.5%)
- Worst cloud provider: AWS — 2,103 assets, avg vuln score 47/100
- Worst region: us-east-1 (1,089 assets, 73 critical-risk)
- Top categories: Compute, Storage, IAM, Database, Container
```

**Copilot summary:**

```
Here's where you stand:

• Scale: 4,217 cloud assets across AWS, Azure, and GCP.
• Critical risk count: 184 — the urgent list.
• The number that should worry you most: 89 assets have ZERO endpoint
  protection. No Defender, no CrowdStrike, no agent at all.
• 22.5% of your estate is internet-facing.
• AWS us-east-1 is your worst region (1,089 assets, 73 critical-risk).

The 89 unprotected workloads are the single biggest issue. Want me to
narrow it to the ones that are also internet-facing?
```

### 👤 You

```
Yes — show me the internet-facing critical ones with named resources.
```

### 🤖 Copilot

**Tool call:**

```
🔧 Calling: Upwind_Internet_Facing_Critical_Risk
   ⏱  Running KQL against UpwindLogsAssets_CL (last 7d)…
   ✓ Returned 25 rows · 0.41s
```

**Tool result:**

```
Internet-facing critical risk: 213 exposed assets with critical or high risk.
- aws/us-east-1/acct-prd-001: 47 exposed assets, max combined risk score 271/300
    • prd-api-gateway-01 (EC2): Critical network risk, exploitable CVE-2024-3094, no Defender
    • prd-jenkins-controller (EC2): Critical vuln risk (Log4Shell still unpatched), public 0.0.0.0/0 on 8080
    • s3-customer-exports-prd: Public bucket, contains PII
- azure/eastus/sub-prod: 38 exposed assets — 12 critical network, 9 critical vulnerability
    • prd-vm-bastion-01 (VM): SSH open to internet, weak crypto
- gcp/us-central1/proj-prod-data: 22 exposed — 8 storage buckets with public read
- 26 of these 213 are unprotected by ANY agent
- Top resource types: EC2, S3, AKS Ingress, GCS, Cloud Run
```

**Copilot summary:**

```
You have 213 internet-facing critical/high risk assets. Three need
immediate attention:

1. prd-jenkins-controller (AWS) — Log4Shell exploit, public on 8080, no Defender.
   This is the "if I were the attacker" target. Patch tonight.

2. s3-customer-exports-prd — public bucket with PII. Restrict access this morning.

3. prd-api-gateway-01 — CVE-2024-3094 (xz backdoor), no Defender.

The 26 unprotected ones are a separate emergency — they're exposed AND
blind. Want me to check if any of them have runtime detections firing?
```

### 👤 You

```
Yes — and tier them so I know which to take to incident response.
```

### 🤖 Copilot

**Tool call:**

```
🔧 Calling: Upwind_Detection_Risk_Triage
   ⏱  Running KQL against UpwindLogsAssets_CL (last 7d)…
   ✓ Returned 6 rows · 0.29s
```

**Tool result:**

```
Detection-risk triage: 421 active detections across cloud workloads.
- Tier-1 Containment (Critical + sensitive/public): 38 — ENGAGE INCIDENT RESPONSE
- Tier-2 Investigate: 142 | Tier-3 Watchlist: 241
- On sensitive assets: 87 | On internet-facing assets: 134
- Top MITRE tactics: Credential Access, Exfiltration, Persistence, Defense Evasion
- Top techniques: T1078 (Valid Accounts), T1567 (Exfil over web), T1550 (Use Alt Authentication), T1611 (Container Escape)
- Top rules: 'Suspicious AWS::AssumeRole from new ASN', 'Outbound to known C2 IP', 'Container privilege escalation', 'Mass S3 enumeration'
- Highest scoring detection: 96/100 — 'Mass GetObject calls from EC2 with no prior history' (prd-app-server-01)
- Worst region: aws/us-east-1 (167 detections, 19 Tier-1)
```

**Copilot summary:**

```
38 Tier-1 Containment items need IR right now. The standout:

▸ prd-app-server-01 — detection score 96/100, "Mass GetObject calls from
  EC2 with no prior history". That's a textbook exfiltration pattern.
  Cross-referencing with the previous tool call: prd-app-server-01 is
  internet-facing AND on the sensitive-data list. Triple-confirmed.

Suggested action chain:
1. Isolate prd-app-server-01 via Defender XDR now.
2. Block S3 GetObject from that instance role.
3. Open IR ticket: T1567 exfiltration, owner = cloud-sec on-call.

Should I draft the IR ticket text?
```

---

## Session 2 — "What's my compliance exposure?"

### 👤 You

```
Where is my sensitive data exposed? PCI, PII, PHI — anything regulated.
```

### 🤖 Copilot

**Tool call:**

```
🔧 Calling: Upwind_Sensitive_Data_Exposure
   ✓ Returned 25 rows · 0.38s
```

**Tool result:**

```
Sensitive data exposure: 1,134 assets hold sensitive data.
- Sensitive AND critical/high risk: 287 (the urgent list)
- Sensitive AND internet-facing: 142 (the very urgent list)
- Sensitive AND unprotected by EDR: 41 (Tier-0 emergency)
- PII: 612 assets | PCI: 218 | PHI: 134 | Secrets/Credentials: 71
- Worst case: s3-payments-archive-prd — PCI + PII + public + no Defender + KEV-affected
- Worst region: aws/us-east-1 (89 sensitive+critical), azure/eastus (62 sensitive+critical)
- Max vuln score on sensitive asset: 94/100
```

**Copilot summary:**

```
Compliance exposure summary:

• 1,134 assets hold sensitive data.
• 142 of them are internet-facing — that's your audit/breach surface.
• 41 are sensitive AND have no EDR — Tier-0 emergency.
• One asset, s3-payments-archive-prd, is the perfect storm:
    - Contains PCI + PII data
    - Public bucket
    - No Defender for Storage
    - KEV-affected vulnerabilities
  Fix this one bucket today; it would be a single-incident headline.

PCI exposure (218 assets) is the highest-risk regulated category — that's
the one that triggers fine schedules. Want me to break it down by account?
```

---

## Session 3 — "Patch this week"

### 👤 You

```
Give me the patch-this-week list — KEV CVEs on internet-facing assets,
prioritized.
```

### 🤖 Copilot

**Tool call:**

```
🔧 Calling: Upwind_Vulnerability_Hotspots
   ✓ Returned 25 rows · 0.26s
```

**Tool result:**

```
Vulnerability hotspots: 782 vulnerable assets, 4,891 unique CVEs.
- KEV-affected (CISA known exploited): 156 assets (URGENT)
- KEV + internet-facing: 47 — the patch-now list
- Max CVEs on one asset: 312 (legacy-jenkins-prd, EOL OS)
- aws/us-east-1/acct-prd-001: 218 vulnerable — Log4Shell, OpenSSL, Spring4Shell still present
- azure/eastus/sub-prod: 164 — many on Linux VMs missing apt updates
- gcp/us-central1/proj-prod-data: 91 — outdated GKE node pools
- Top vulnerable technologies: Apache Log4j, OpenSSL, Spring, NGINX, Tomcat, Node.js (Active LTS expired)
- Avg vuln score: 58/100
```

**Copilot summary:**

```
The patch-this-week list isn't 4,891 CVEs. It's 47.

That's the count of assets that are BOTH:
- Affected by a CISA Known Exploited Vulnerability (proven in-the-wild
  exploitation), AND
- Internet-facing.

Top of the list by tech stack:
1. Apache Log4j — Log4Shell still present on AWS us-east-1 / acct-prd-001.
2. OpenSSL — multiple, including legacy-jenkins-prd (312 CVEs on one host;
   that asset should be decommissioned, not patched).
3. Spring4Shell — still showing up in production deployments.

Want me to draft the email to the platform team with the 47-asset list?
```

---

## What you just saw

Three SOC conversations, ~five minutes of total chat time, **zero KQL written by the analyst**.

Each conversation chained multiple tools, cross-referenced findings, and arrived at a named, actionable next step. That's the workflow these six tools enable.

---

## Pro tips for live demo

| Move | Why it lands |
|---|---|
| Start with the **posture summary** every time | It frames the scope and gives Copilot context for follow-ups |
| Always ask a follow-up like "narrow to internet-facing" | Shows the tools chain naturally — not standalone Q&A |
| Use the phrase "what should I do about it?" | Triggers Copilot to chain another tool — the agentic moment |
| When a result mentions a named asset, ask "is there a detection on it?" | This is the cross-tool money shot for the room |
| End with the IR-ticket draft prompt | Concrete deliverable lands the demo |

---

→ Next: [Tool reference — deep dive on each of the six tools](06-tool-reference.md)
