# 7. Troubleshooting

The 10 most common gotchas customers hit. Each one with the symptom, the cause, and the fix.

---

## 🟥 KQL validation errors

### Symptom
You paste KQL into the **New tool** panel, click **Validate**, and see red:

```
✗ Validation failed
  'UpwindLogsAssets_CL' could not be resolved as a table.
```

### Cause
Either:
1. The table doesn't exist yet in the workspace (connector not yet ingesting), OR
2. The table name has a different suffix in your tenant (`_CL` is appended automatically by Log Analytics — make sure you're not double-appending).

### Fix
Verify the table name in the Defender portal **Logs** view:
```kql
search "Upwind"
| distinct $table
```

Use the exact name returned. If you're in a sandbox without real data, switch to `UpwindLogsAssetsDemo_CL` and seed via [LogSeeder](https://github.com/MitchellGulledge3/sentinel-logseeder).

---

## 🟥 "Dynamic property does not exist"

### Symptom
```
✗ Validation failed
  Cannot find property 'level' of dynamic column 'network_risk'.
```

### Cause
The Upwind connector schema uses **dynamic objects** (`network_risk = {score, level, reason}`). If your connector version is old, the property names may differ slightly.

### Fix
Inspect a row:
```kql
UpwindLogsAssets_CL
| take 1
| project network_risk, vulnerability_risk, detection_risk
```

Adjust `tostring(network_risk.level)` to match whatever property name your data uses. Common alternatives: `severity`, `risk_level`, `Level`.

---

## 🟥 VS Code can't see the tools

### Symptom
After reload, the Copilot Chat status bar shows:
```
✗ MCP: sentinel-upwind disconnected
```
or
```
✓ MCP: sentinel-upwind connected (0 tools)
```

### Cause (in order of likelihood)
1. **Bad token** — the `Bearer` you pasted is expired or wrong-scoped.
2. **Wrong URL** — `<your-tenant>` placeholder still in `.vscode/mcp.json`.
3. **Tools deployed but disabled** — the toggle is OFF in the portal.
4. **MCP server URL hasn't propagated** — wait 60 seconds after enabling a tool.

### Fix
Run through these in order:

```bash
# 1. Get a fresh token
az account get-access-token --resource https://sentinel.microsoft.com

# 2. Verify the MCP endpoint reachable
curl -H "Authorization: Bearer <token>" \
  https://<your-tenant>.sentinel.microsoft.com/mcp/tools
```

You should get back JSON listing the six tools. If you get HTTP 401, the token is wrong. If HTTP 404, the URL is wrong. If empty list, the tools aren't enabled.

---

## 🟥 Tool runs in the portal Test tab but returns 0 rows

### Symptom
The **Test** tab in the portal shows the tool ran successfully — `0 rows returned · 0.31s`.

### Cause
- No data in the last 7 days.
- Time window too narrow.
- Filter too tight (e.g., `where cloud_provider == "aws"` but your data only has Azure).

### Fix
Loosen the filter temporarily:
```kql
UpwindLogsAssets_CL
| where TimeGenerated >= ago(30d)
| summarize count() by cloud_provider
```

If this returns 0 rows, your connector isn't ingesting. Check the Function App logs.

---

## 🟥 Copilot picks the wrong tool

### Symptom
You ask "show me sensitive data" and Copilot calls `Upwind_Cloud_Risk_Posture_Summary` instead of `Upwind_Sensitive_Data_Exposure`.

### Cause
The tool **descriptions** are how the LLM routes. If two descriptions are too similar, the LLM picks the first/most-recent one.

### Fix
Tighten the descriptions. Make sure each tool's description contains the **unique** keywords for its job:
- `Sensitive_Data_Exposure` description must include "PII", "PCI", "PHI", "sensitive data", "data exposure", "compliance"
- `Internet_Facing_Critical_Risk` must include "public", "internet-facing", "exposed", "blast radius"

The descriptions in [tool reference](06-tool-reference.md) are already tuned for routing. Use them as-is.

---

## 🟥 Tool returns data but Copilot summary is wrong

### Symptom
The tool result is correct (you can see the raw KQL output), but Copilot's natural-language summary misinterprets a number.

### Cause
LLM hallucination — particularly on percentage math or relative comparisons.

### Fix
- Use Copilot **Agent** mode (not Ask mode) — Agent mode is more grounded in tool output.
- If the math matters (e.g., for a board deck), copy the **raw tool result** into the report, not the LLM summary.
- For high-stakes numbers, ask Copilot to "quote the exact numbers from the tool output" — it'll skip the synthesis step.

---

## 🟥 "Too many requests" / rate limit

### Symptom
After several tool calls in a row:
```
✗ HTTP 429: rate limit exceeded
```

### Cause
The Sentinel data lake MCP endpoint has per-user rate limits (typically 60 calls/min in GA).

### Fix
- Wait 60 seconds.
- For demo work, don't loop the same prompt repeatedly — Copilot caches tool results within a conversation.
- For automation, use the API path (not the UI path) and request a higher rate limit through your Microsoft account team.

---

## 🟥 Token expires mid-demo

### Symptom
Mid-conversation, Copilot suddenly returns:
```
✗ MCP call failed: HTTP 401
```

### Cause
Bearer tokens are valid for ~60 minutes. They don't auto-refresh in VS Code's MCP client (as of 1.95).

### Fix
- For demos, grab a fresh token right before you start.
- For day-to-day work, set up a token-refresh script:
  ```bash
  # Save as ~/refresh-sentinel-token.sh
  TOKEN=$(az account get-access-token --resource https://sentinel.microsoft.com --query accessToken -o tsv)
  echo "$TOKEN" | pbcopy
  echo "Token refreshed and copied to clipboard."
  ```
- When VS Code re-prompts for the token, paste the new one.

---

## 🟥 Tool description appears truncated in Copilot Chat

### Symptom
Hovering a tool in Copilot Chat shows the description cut off at ~150 characters.

### Cause
Some MCP clients truncate descriptions in the UI. The LLM still receives the full text — it's just the human-facing tooltip that's short.

### Fix
- Front-load the most-important keywords in the first sentence.
- Put the longer rationale at the end.
- The descriptions in [tool reference](06-tool-reference.md) follow this pattern.

---

## 🟥 Cross-tenant scenarios — Upwind data in one tenant, agent in another

### Symptom
You want VS Code in tenant A to call Upwind tools in tenant B's Sentinel workspace.

### Cause
The MCP server is per-tenant by design — tokens are tenant-scoped.

### Fix
- Use **Azure Lighthouse** to delegate Sentinel read access from B to A's identities.
- Then issue tokens from A's identity scoped to B's tenant: `az account get-access-token --tenant <B's tenant id> --resource https://sentinel.microsoft.com`.
- Update `.vscode/mcp.json` with B's tenant URL.

This is a common MSSP / partner pattern.

---

## Still stuck?

| Problem area | Where to escalate |
|---|---|
| Upwind connector / Function App issues | Upwind support (support@upwind.io) |
| Sentinel data lake / MCP server | Microsoft support via Azure portal |
| Tool KQL / business logic | Open an issue on this repo |
| VS Code MCP client behavior | [VS Code GitHub issues](https://github.com/microsoft/vscode/issues) |
| Copilot routing / agent behavior | [VS Code Copilot Chat issues](https://github.com/microsoft/vscode-copilot-release) |

---

→ Back to: [README](../README.md)
