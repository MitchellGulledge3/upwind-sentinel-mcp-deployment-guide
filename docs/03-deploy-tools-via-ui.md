# 3. Deploy the tools via the Defender portal (UI)

> 🎯 **Goal:** Add all six Upwind MCP tools to your Sentinel data lake in 20 minutes, entirely through the Defender portal — no scripts, no APIs, no DevOps pipeline.

You'll repeat the same five-click loop six times. Once you've done it for the first tool, the rest is muscle memory.

---

## The five-click loop (preview)

For each tool:

```
1. Open the Defender portal MCP Tools page
2. Click "+ New tool"
3. Paste the name + description + KQL
4. Click "Validate" → "Save"
5. Toggle the tool to "Enabled"
```

---

## Step 0 — Open the portal

1. Browser → **https://security.microsoft.com**
2. Sign in with your Sentinel Contributor account.
3. Left nav → **Sentinel** → **Configuration** → **MCP Tools**.

> 📝 **If you don't see "MCP Tools" in the nav:** your tenant doesn't have data-lake MCP enabled yet. See [prerequisites](02-prerequisites.md#-the-sentinel-mcp-server-is-reachable).

You should see something like this:

```
┌────────────────────────────────────────────────────────────────────┐
│  Defender Portal — Sentinel — MCP Tools                            │
├────────────────────────────────────────────────────────────────────┤
│  Tools registered in this workspace:                               │
│                                                                    │
│  [ + New tool ]    [ Import from JSON ]    [ Refresh ]            │
│                                                                    │
│  Name                              Status     Last modified        │
│  ─────────────────────────────────────────────────────────────     │
│  (no tools yet)                                                    │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## Step 1 — Add the first tool: `Upwind_Cloud_Risk_Posture_Summary`

### 1a. Click `+ New tool`

A side panel opens. It has four fields:

| Field | What goes in it |
|---|---|
| **Name** | The exact identifier the agent calls (snake_case, no spaces) |
| **Display name** | Human-readable label |
| **Description** | Plain-English explanation the agent uses to decide *when* to call this tool |
| **KQL query** | The query body |

### 1b. Fill it in

**Name:**
```
Upwind_Cloud_Risk_Posture_Summary
```

**Display name:**
```
Upwind — Cloud Risk Posture Summary
```

**Description** *(paste exactly — this is what the LLM reads to decide when to call your tool):*
```
Executive cloud risk posture across AWS, Azure, and GCP. Returns total
asset counts, critical and high risk counts, internet-facing count,
sensitive-data counts at rest and in transit, count of assets unprotected
by any EDR/CWPP, coverage by Defender for Cloud and CrowdStrike Falcon,
average risk scores by category, and a breakdown by cloud provider. Use
this first when a user asks about overall cloud security posture, board
reporting, or "how exposed are we right now?".
```

**KQL query** *(copy-paste from [`tools/Upwind_Cloud_Risk_Posture_Summary.kql`](../tools/Upwind_Cloud_Risk_Posture_Summary.kql)):*
```kql
UpwindLogsAssets_CL
| where TimeGenerated >= ago(7d)
| extend
    NetRiskLvl = tostring(network_risk.level),
    VulnRiskLvl = tostring(vulnerability_risk.level),
    DetectRiskLvl = tostring(detection_risk.level),
    PrivRiskLvl = tostring(high_privilege_risk.level),
    NetRiskScore = toint(network_risk.score),
    VulnRiskScore = toint(vulnerability_risk.score),
    DetectRiskScore = toint(detection_risk.score),
    PrivRiskScore = toint(high_privilege_risk.score),
    HasPublicIp = array_length(public_ip_addresses) > 0,
    HasSensitiveAtRest = tobool(sensitive_data_at_rest.has_sensitive_data),
    HasSensitiveInTransit = tobool(sensitive_data_in_transit.has_sensitive_data),
    Unprotected = protected_by == "none" or isempty(protected_by)
| summarize
    Assets = count(),
    CriticalRisk = countif(NetRiskLvl == "Critical" or VulnRiskLvl == "Critical" or DetectRiskLvl == "Critical" or PrivRiskLvl == "Critical"),
    HighRisk = countif(NetRiskLvl == "High" or VulnRiskLvl == "High" or DetectRiskLvl == "High" or PrivRiskLvl == "High"),
    InternetFacing = countif(HasPublicIp),
    SensitiveAtRest = countif(HasSensitiveAtRest),
    SensitiveInTransit = countif(HasSensitiveInTransit),
    UnprotectedAssets = countif(Unprotected),
    DefenderProtected = countif(protected_by == "Microsoft Defender for Cloud"),
    CrowdStrikeProtected = countif(protected_by == "CrowdStrike Falcon"),
    AvgNetRiskScore = avg(NetRiskScore),
    AvgVulnRiskScore = avg(VulnRiskScore),
    AvgPrivRiskScore = avg(PrivRiskScore),
    CloudProviders = make_set(cloud_provider, 10),
    Regions = make_set(region, 15),
    TopCategories = make_set(category, 15)
    by cloud_provider
| order by Assets desc
| take 20
```

> 💡 **If you're in a demo/proof-of-value tenant without production data**, change line 1 from `UpwindLogsAssets_CL` → `UpwindLogsAssetsDemo_CL`. Everything else stays identical.

### 1c. Click `Validate`

The portal compiles the KQL and runs it against zero rows to confirm the syntax. You should see:

```
✓ Query validated successfully (0.04s)
  Returns 0 rows (no data in time range OR query is structurally valid)
```

If you see a red error, jump to [troubleshooting](07-troubleshooting.md#kql-validation-errors).

### 1d. Click `Save`

The tool is created in **Disabled** state.

### 1e. Toggle `Enabled` → ON

You'll see:

```
✓ Upwind_Cloud_Risk_Posture_Summary is now live.
  MCP endpoint: https://<your-tenant>.sentinel.microsoft.com/mcp/tools/Upwind_Cloud_Risk_Posture_Summary
```

🎉 **One down. Five to go.**

---

## Step 2 — Repeat for the other five tools

The loop is identical. Below are the **name + description** for each remaining tool. The KQL bodies are in the [`tools/`](../tools/) folder — open each file, copy the contents into the KQL field.

### Tool 2: `Upwind_Internet_Facing_Critical_Risk`

**Display name:** `Upwind — Internet-Facing Critical Risk`

**Description:**
```
Internet-exposed assets that also carry critical or high network,
vulnerability, or detection risk. Returns the public-facing blast radius
grouped by cloud / account / region, with example named resources,
combined risk scores, and counts of unprotected assets. Use when a user
asks about public exposure, the "patch this week" list, what an attacker
would target first, or pen-test prep.
```

**KQL:** [`tools/Upwind_Internet_Facing_Critical_Risk.kql`](../tools/Upwind_Internet_Facing_Critical_Risk.kql)

---

### Tool 3: `Upwind_Sensitive_Data_Exposure`

**Display name:** `Upwind — Sensitive Data Exposure`

**Description:**
```
Assets holding sensitive data (PII, PCI, PHI, secrets, credentials)
cross-referenced with risk posture and exposure. Tiers the population
into sensitive+critical, sensitive+internet-facing, and the Tier-0
emergency: sensitive AND unprotected by any agent. Use when a user asks
about data exposure, GDPR/PCI/HIPAA reporting, DLP triage, or the worst
data-breach surface.
```

**KQL:** [`tools/Upwind_Sensitive_Data_Exposure.kql`](../tools/Upwind_Sensitive_Data_Exposure.kql)

---

### Tool 4: `Upwind_High_Privilege_Risk_Hunt`

**Display name:** `Upwind — High-Privilege Risk Hunt`

**Description:**
```
IAM blast-radius hotspots across AWS, Azure, and GCP. Identifies
overprivileged service accounts, cross-account assumeRole abuse,
AdministratorAccess attachments, and Owner@subscription / roles/editor
assignments. Computes a blast factor that compounds privilege with
network exposure and vulnerability presence. Use when a user asks about
IAM risk, "keys to the kingdom", zero-trust gap analysis, or identity
audit.
```

**KQL:** [`tools/Upwind_High_Privilege_Risk_Hunt.kql`](../tools/Upwind_High_Privilege_Risk_Hunt.kql)

---

### Tool 5: `Upwind_Vulnerability_Hotspots`

**Display name:** `Upwind — Vulnerability Hotspots`

**Description:**
```
CVE hotspots by cloud account, region, and technology. Highlights
CISA Known Exploited Vulnerabilities (KEV) and the intersection of
KEV-affected AND internet-facing — the patch-tonight list. Returns
total CVEs, max CVEs per asset, top vulnerable technologies, and
average vulnerability score. Use when a user asks about CVE
prioritization, KEV exposure, patch planning, or Log4Shell / OpenSSL /
Spring4Shell / similar.
```

**KQL:** [`tools/Upwind_Vulnerability_Hotspots.kql`](../tools/Upwind_Vulnerability_Hotspots.kql)

---

### Tool 6: `Upwind_Detection_Risk_Triage`

**Display name:** `Upwind — Detection Risk Triage`

**Description:**
```
Runtime detections tiered by business impact. Tier-1 Containment
(critical detection on sensitive or public asset) requires incident
response; Tier-2 Investigate; Tier-3 Watchlist. Returns counts by
tier, MITRE ATT&CK tactic and technique breakdown, top detection
rules, and per-region distribution. Use when a user asks about active
threats, runtime alerts, MITRE coverage, IR engagement, or daily SOC
triage.
```

**KQL:** [`tools/Upwind_Detection_Risk_Triage.kql`](../tools/Upwind_Detection_Risk_Triage.kql)

---

## Step 3 — Verify all six tools are live

Return to the **MCP Tools** page. You should now see:

```
┌────────────────────────────────────────────────────────────────────┐
│  Defender Portal — Sentinel — MCP Tools                            │
├────────────────────────────────────────────────────────────────────┤
│  Tools registered in this workspace:           [ + New tool ]      │
│                                                                    │
│  Name                                     Status      Modified     │
│  ─────────────────────────────────────────────────────────────     │
│  Upwind_Cloud_Risk_Posture_Summary        ✓ Enabled   just now     │
│  Upwind_Internet_Facing_Critical_Risk     ✓ Enabled   just now     │
│  Upwind_Sensitive_Data_Exposure           ✓ Enabled   just now     │
│  Upwind_High_Privilege_Risk_Hunt          ✓ Enabled   just now     │
│  Upwind_Vulnerability_Hotspots            ✓ Enabled   just now     │
│  Upwind_Detection_Risk_Triage             ✓ Enabled   just now     │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

All six green. You're done with the portal.

---

## Step 4 — Smoke-test one tool in the portal (optional but recommended)

Click any tool row → **Test** tab → click **Run**. You should see real data in the result panel within a couple of seconds.

```
┌────────────────────────────────────────────────────────────────────┐
│  Test: Upwind_Cloud_Risk_Posture_Summary                           │
├────────────────────────────────────────────────────────────────────┤
│  ▶ Run                                                             │
│                                                                    │
│  Results:                                                          │
│  cloud_provider | Assets | CriticalRisk | InternetFacing | ...     │
│  aws            | 2103   | 73           | 489            | ...     │
│  azure          | 1247   | 58           | 312            | ...     │
│  gcp            | 867    | 53           | 146            | ...     │
│                                                                    │
│  ✓ 3 rows · 0.31s                                                  │
└────────────────────────────────────────────────────────────────────┘
```

If you see your actual cloud-provider distribution, **the deployment is good**. Move on to wiring VS Code.

---

## What just happened (for the technically curious)

Each "tool" you saved is now an MCP resource discoverable at:

```
GET https://<your-tenant>.sentinel.microsoft.com/mcp/tools
```

When an agent calls one (e.g., VS Code Copilot Chat picks `Upwind_Sensitive_Data_Exposure`), the Sentinel MCP server:

1. Authenticates the caller via Entra ID.
2. Authorizes against Sentinel RBAC — the caller must have read access to the table.
3. Executes the KQL against your data lake.
4. Returns the result as MCP-formatted content the agent renders.

No data leaves your tenant. No code runs outside Microsoft. The tool definition is just the saved KQL + metadata.

---

## Common questions

**Q: Can I edit a tool after saving it?**
Yes. Click the tool → **Edit** → modify any field → **Validate** → **Save**. Changes take effect immediately for new calls.

**Q: Can I version-control these tools?**
Yes — click **Export to JSON** on the MCP Tools page. Commit the JSON to git. The companion repo also stores the KQL files separately so diffs are readable.

**Q: How do I delete a tool?**
Click the tool row → **Delete**. Or toggle **Enabled** → OFF to keep the definition but hide it from agents.

**Q: Who can call my tools?**
Anyone in your tenant who has Sentinel `Reader` (or higher) on the workspace. Same RBAC as KQL queries today.

**Q: Will these tools show up in Copilot for Security automatically?**
Yes, in tenants that have both Copilot for Security and the data-lake MCP server. Open Copilot for Security → Sources → you'll see the six Upwind tools listed under Sentinel.

---

→ Next: [Connect VS Code to the MCP server](04-vscode-mcp-client.md)
