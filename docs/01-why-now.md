# 1. Why now

## The 30-second version

Your security team already has Upwind. Your security team already has Sentinel. What changed in 2025 is that **MCP** — the Model Context Protocol — became the universal way agents call tools, and Microsoft made it native inside the Sentinel data lake.

That means the same Upwind risk signal you've been paying for can now be reasoned about by **any AI agent** — from VS Code Copilot to a Foundry agent to a Claude desktop session — using **natural-language questions instead of KQL**.

This guide deploys six purpose-built Upwind tools so your analysts can stop writing queries and start asking questions.

---

## The longer version

### What changed in 2025

Three things converged:

| Force | What it means for you |
|---|---|
| **MCP became the standard** | OpenAI, Anthropic, Microsoft, Google all support it. Tools written once are callable by every major agent runtime. |
| **Sentinel data lake went GA** | A single, queryable, long-retention store for security data — and crucially, with native MCP server support inside the Defender portal. |
| **Copilot for Security entered every SOC** | Analysts now expect to *ask* — not write KQL. The bottleneck moved from "do we have the data?" to "can I get it without learning the schema?" |

Before this convergence, exposing Upwind data to an AI agent meant: write a KQL query, save it as a function, write a wrapper API, register the wrapper as a plugin, hope the agent picks it up. Multiple hops, multiple owners, multiple things that break.

After: **paste KQL into a form in the Defender portal, click Save, the tool is live for every MCP-aware agent in your tenant.**

That's why now.

---

### The customer ask we kept hearing

> *"We have Upwind. We have Sentinel. We have Copilot. But getting our Tier-1 analyst to ask 'where is my sensitive data exposed?' and have it actually call Upwind data… that's still a project."*

This guide closes that gap. Twenty minutes, all in the browser.

---

### What "agentic SOC" looks like with Upwind tools deployed

```
Analyst: "What's my biggest cloud risk right now?"
   ↓
Copilot calls Upwind_Cloud_Risk_Posture_Summary
   ↓ → "4,217 assets. 184 critical. 89 unprotected. AWS us-east-1 is worst."
Analyst: "Show me the internet-facing critical ones."
   ↓
Copilot calls Upwind_Internet_Facing_Critical_Risk
   ↓ → "213 exposed assets. prd-jenkins-controller has Log4Shell on 8080 with no Defender."
Analyst: "Is there a runtime detection on it?"
   ↓
Copilot calls Upwind_Detection_Risk_Triage
   ↓ → "Yes — Tier-1 Containment. Suspicious AssumeRole from new ASN."
Analyst: "Isolate it via Defender XDR."
```

Three minutes. Zero KQL. One Copilot session.

---

### Why this is hard to do without these tools

Try asking a generic LLM "what's my Upwind cloud risk?" today. It can't:

- It doesn't know your table name (`UpwindLogsAssets_CL`).
- It doesn't know the schema — Upwind uses **dynamic risk objects** (`network_risk = {score, level, reason}`) not flat columns.
- It doesn't know your KEV scoring logic, your Tier-1 containment thresholds, or your sensitive-data taxonomy.

These six tools encode all of that. The LLM just picks the right one for the question.

---

### The cost-benefit, plain English

| Without these tools | With these tools |
|---|---|
| Analyst writes a one-off KQL every time, asks "is this the right schema?" | Analyst asks the question in English, gets the answer in seconds |
| Schema changes break every notebook | Schema changes are absorbed by re-saving one tool |
| The CISO's monthly Upwind review is a Tuesday-night PowerPoint scramble | The CISO asks Copilot for the summary, pastes it into the deck |
| Copilot for Security has no idea Upwind data exists | Copilot for Security calls Upwind tools natively |

You're not buying anything new. You're unlocking what you already have.

---

### What "shared customer" means here

If you're reading this, you're licensed for **both Upwind and Microsoft Sentinel**. This guide is for that audience specifically. If you're an Upwind customer without Sentinel, the Upwind product team can tell you about Upwind's native UI. If you're a Sentinel customer without Upwind, the MCP pattern works for any vendor — but you'll be substituting your own table names and KQL.

---

→ Next: [Prerequisites](02-prerequisites.md)
