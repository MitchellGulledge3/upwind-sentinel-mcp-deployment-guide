# 2. Prerequisites

Before you start the 20-minute walkthrough, confirm each row below.

---

## ✅ Licenses

| Item | What you need | How to check |
|---|---|---|
| **Microsoft Sentinel** | Active workspace in your Azure tenant | Azure portal → Sentinel → Workspaces |
| **Sentinel data lake** | Enabled (GA or preview, either works) | Defender portal → Settings → Sentinel → Data lake |
| **Upwind** | Active tenant with Sentinel connector enabled | Upwind console → Integrations → Microsoft Sentinel |
| **Copilot for Security** *(optional but recommended)* | Any SKU | Defender portal → Copilot |
| **VS Code 1.95 or later** | For the MCP client | `code --version` |

If any row is missing, stop here and talk to your Microsoft / Upwind account team before continuing.

---

## ✅ Identity & roles

You'll need **one** of these roles on the Sentinel workspace:

- **Microsoft Sentinel Contributor**
- **Log Analytics Contributor**
- **Security Administrator** (tenant-level — overkill but works)

Verify with Azure CLI:

```bash
az role assignment list --assignee <your-upn> --scope /subscriptions/<sub-id>/resourceGroups/<rg> --query "[].roleDefinitionName"
```

You should see one of the roles above.

---

## ✅ Upwind data is flowing

The whole guide assumes `UpwindLogsAssets_CL` has recent data. Verify in two clicks:

1. Open the **Defender portal** → **Sentinel** → **Logs**.
2. Run:
   ```kql
   UpwindLogsAssets_CL
   | where TimeGenerated >= ago(24h)
   | summarize count() by cloud_provider
   ```

You should see rows. If the table is empty:

- Confirm the **Upwind Sentinel Function App connector** is deployed and running. Check the Function App in Azure portal → Functions → Monitor → last invocation should be < 1 hour ago.
- Confirm the **Upwind API credentials** stored in the Function App configuration are valid.
- If you're using a sandbox / pre-production tenant without the real connector, you can substitute `UpwindLogsAssetsDemo_CL` and seed sample data using [Sentinel LogSeeder](https://github.com/MitchellGulledge3/sentinel-logseeder).

> 💡 **Demo-mode tip:** every KQL file in this guide can be search-and-replaced from `UpwindLogsAssets_CL` to `UpwindLogsAssetsDemo_CL` for tenants without production Upwind data. Useful for proof-of-value before purchase.

---

## ✅ The Sentinel MCP server is reachable

The Sentinel data lake exposes an MCP endpoint at:

```
https://<your-tenant>.sentinel.microsoft.com/mcp
```

Quick check (you'll get HTTP 401 because you're not authenticated yet — that's expected and confirms the endpoint exists):

```bash
curl -I https://<your-tenant>.sentinel.microsoft.com/mcp
```

If you get HTTP 404 or a DNS error, the data lake MCP server isn't enabled in your tenant. File a support ticket through your Microsoft account team — this is usually a one-click backend toggle.

---

## ✅ VS Code with MCP support

VS Code added native MCP client support starting in version 1.95.

```bash
code --version
# Should print 1.95.x or higher
```

If you're below that, update via:
- macOS: `brew upgrade --cask visual-studio-code`
- Windows: `winget upgrade Microsoft.VisualStudioCode`

You'll also want the **GitHub Copilot Chat** extension installed (the MCP client lives inside Copilot Chat by default).

---

## ✅ A safe place to test

Recommended: create a **non-production workspace** or **named query collection** for the first deployment. Once you've validated the tools, promote them to production.

The six tools in this guide are **read-only** (all `summarize` / `project` — no `.create`, no `.delete`, no `.set-or-append`). They cannot modify data. Worst-case impact of a bad tool deploy: the tool returns the wrong narrative until you fix it.

---

## Checklist before you click to the next page

- [ ] Sentinel workspace + data lake enabled
- [ ] Upwind connector running, data visible
- [ ] You have Sentinel Contributor or equivalent
- [ ] `https://<your-tenant>.sentinel.microsoft.com/mcp` returns 401 (not 404)
- [ ] VS Code 1.95+ with Copilot Chat installed

If every box is checked, you're ready.

→ Next: [Deploy the tools via the Defender portal](03-deploy-tools-via-ui.md)
