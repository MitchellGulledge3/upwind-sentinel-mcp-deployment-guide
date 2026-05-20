# 🟦 Upwind × Microsoft Sentinel — Custom MCP Tools Deployment Guide

> **For shared customers deploying the Upwind custom MCP tools into their own Microsoft Sentinel tenant — entirely via the Defender portal UI (no scripts, no APIs, no DevOps).**

---

## TL;DR

You already pay for Upwind and Sentinel. This guide turns your existing Upwind telemetry into **six agent-callable MCP tools** so VS Code, GitHub Copilot, Copilot for Security, Foundry agents, Claude, and ChatGPT can reason over your cloud-risk posture using natural language.

Total time: **~20 minutes**, all in the browser.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Upwind (CNAPP)  ──►  Sentinel (UpwindLogsAssets_CL)  ──►           │
│                                                                     │
│              ──►  6 custom MCP tools (added via Defender portal)    │
│                                                                     │
│                       ──►  VS Code · Copilot · Foundry · any agent  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📚 What's in this guide

| # | Doc | What it covers |
|---|---|---|
| 1 | [Why now](docs/01-why-now.md) | The business case — what changed and why this matters today |
| 2 | [Prerequisites](docs/02-prerequisites.md) | What you need before you start (roles, licenses, connector) |
| 3 | [Deploy tools via the Defender portal](docs/03-deploy-tools-via-ui.md) | **The 20-minute UI walkthrough** — add all six tools by clicking buttons |
| 4 | [Connect VS Code to the MCP server](docs/04-vscode-mcp-client.md) | Wire VS Code's MCP client to the Sentinel MCP server |
| 5 | [Example VS Code session](docs/05-example-vscode-session.md) | Full transcript: the exact prompts, the exact terminal output |
| 6 | [Tool reference](docs/06-tool-reference.md) | Deep explanation of each of the six tools — what it does, when to use it, the KQL behind it |
| 7 | [Troubleshooting](docs/07-troubleshooting.md) | Common gotchas and how to fix them |

---

## ⚡ Quick start (most readers want this)

1. **Confirm the Upwind Sentinel connector is installed and ingesting** into `UpwindLogsAssets_CL`.
   [Marketplace link](https://learn.microsoft.com/azure/sentinel/data-connectors/upwind) · [Function App template](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Upwind/Data%20Connectors/azuredeploy_UpwindLogsLoader_API_FunctionApp.json)

2. **Open the Defender portal** → `security.microsoft.com` → **Sentinel** → **Configuration** → **MCP Tools**.

3. **Click `+ New tool`** for each of the six KQL files in [`tools/`](tools/). Paste the KQL, set the name & description from [the tool reference](docs/06-tool-reference.md), Save.

4. **In VS Code**, create `.vscode/mcp.json`:
   ```json
   {
     "servers": {
       "sentinel": {
         "type": "http",
         "url": "https://<your-tenant>.sentinel.microsoft.com/mcp",
         "headers": { "Authorization": "Bearer ${input:sentinel_token}" }
       }
     }
   }
   ```

5. **Open Copilot Chat in VS Code** → ask: *"Summarize my Upwind cloud risk posture."*

You'll see the agent call `Upwind_Cloud_Risk_Posture_Summary` and return the executive narrative. [Full transcript here.](docs/05-example-vscode-session.md)

---

## The six tools at a glance

| # | Tool | What it answers | When to use it |
|---|---|---|---|
| 1 | **Cloud Risk Posture Summary** | "How exposed are we across AWS / Azure / GCP — right now?" | QBR · Monthly CISO review · Board prep |
| 2 | **Internet-Facing Critical Risk** | "Which public assets carry critical risk and missing controls?" | Patch-this-week list · Pen-test prep |
| 3 | **Sensitive Data Exposure** | "Where is PII/PCI/PHI/secrets exposed and under-protected?" | Compliance reporting · DLP triage |
| 4 | **High-Privilege Risk Hunt** | "Which identities give an attacker keys-to-the-kingdom?" | Zero-trust gap analysis · IAM audit |
| 5 | **Vulnerability Hotspots** | "What CVEs are CISA-known-exploited AND on public assets?" | Patch prioritization · KEV reporting |
| 6 | **Detection Risk Triage** | "Which runtime detections need IR right now?" | Daily SOC triage · IR engagement |

Each tool returns 8–12 lines of executive-ready narrative with named resources, recommended actions, and clear next-step pivots. See [the tool reference](docs/06-tool-reference.md) for the full breakdown.

---

## Why this exists

Customers who already license Upwind + Sentinel have CNAPP-grade signal sitting in their data lake. Without MCP, that signal is **table-shaped** — analysts have to know KQL, know the schema, and know which question to ask. With MCP, that same signal becomes **conversation-shaped** — anyone with a Copilot chat box can ask the question in plain English and get a multi-cloud, risk-prioritized answer.

This guide ships the conversation layer. Read [Why now](docs/01-why-now.md) for the longer pitch.

---

## What's NOT in this guide (and where to find it)

- **Building MCP tools via API/code** → see the [companion developer repo](https://github.com/MitchellGulledge3/upwind-sentinel-mcp-demo). This guide is UI-only on purpose.
- **Standing up the Sentinel MCP server itself** → that's a one-time tenant install handled by Microsoft. Already done in most tenants that have Sentinel data lake enabled. See [prerequisites](docs/02-prerequisites.md).
- **Building your own custom tools beyond these six** → use the patterns here as templates. Each KQL file is a reference implementation.

---

## Support & feedback

Issues, suggestions, or improvements: open a GitHub issue on this repo, or reach out to your Upwind / Microsoft account team.

---

*Last updated: deployment guide v1.0. Tested against Microsoft Sentinel data lake (Defender portal) and VS Code 1.95+ with built-in MCP support.*
