# 4. Connect VS Code to the MCP server

Now that the six tools are live in your tenant, point VS Code at them. Two minutes.

---

## Step 1 — Confirm VS Code is recent enough

```bash
code --version
```

Should print `1.95.0` or higher. If not, [update VS Code](https://code.visualstudio.com/download) first.

You also need the **GitHub Copilot Chat** extension installed:

```bash
code --install-extension GitHub.copilot-chat
```

---

## Step 2 — Create the MCP config

In any workspace you want Upwind tools available in, create `.vscode/mcp.json`:

```json
{
  "servers": {
    "sentinel-upwind": {
      "type": "http",
      "url": "https://<your-tenant>.sentinel.microsoft.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:sentinel_token}"
      }
    }
  },
  "inputs": [
    {
      "id": "sentinel_token",
      "type": "promptString",
      "description": "Sentinel Bearer token (az account get-access-token --resource https://sentinel.microsoft.com)",
      "password": true
    }
  ]
}
```

Replace `<your-tenant>` with your actual tenant prefix (the same one that appears in the Defender portal URL bar).

> 📝 **Why `${input:sentinel_token}` instead of a hard-coded token?**
> VS Code prompts for the token interactively the first time per workspace, then caches it in the secure OS keychain. The token never lands in `.vscode/mcp.json`. Safe to commit the file to git.

---

## Step 3 — Get a Sentinel access token

In any terminal:

```bash
az account get-access-token \
  --resource https://sentinel.microsoft.com \
  --query accessToken -o tsv
```

Copy the output. It's a long JWT starting with `eyJ…`.

Tokens are valid for ~1 hour. After that, re-run the command and paste the new token when VS Code re-prompts.

> 💡 **For a less manual flow:** use `azure-cli` device-code login + a small helper script that refreshes the token. The companion repo has one in `scripts/refresh-token.sh`. Not strictly required.

---

## Step 4 — Reload VS Code and start Copilot Chat

1. **Reload window:** `Cmd+Shift+P` → "Developer: Reload Window"
2. **Open Copilot Chat:** click the Copilot icon in the right side bar, or `Cmd+Ctrl+I`
3. **Switch to Agent mode** (top of the chat panel — dropdown that says "Ask" by default; pick **Agent**)
4. **Paste the token** when VS Code prompts (one-time per token lifetime)

In the Copilot Chat status bar at the bottom, you should see:

```
✓ MCP: sentinel-upwind connected (6 tools available)
```

If you see "0 tools" or "connection failed", see [troubleshooting](07-troubleshooting.md#vs-code-cant-see-the-tools).

---

## Step 5 — Confirm the six tools are discoverable

In the Copilot Chat panel, type `/` (forward slash). You should see autocomplete suggestions including:

```
/Upwind_Cloud_Risk_Posture_Summary
/Upwind_Internet_Facing_Critical_Risk
/Upwind_Sensitive_Data_Exposure
/Upwind_High_Privilege_Risk_Hunt
/Upwind_Vulnerability_Hotspots
/Upwind_Detection_Risk_Triage
```

You don't actually have to use `/` — the LLM picks the right tool from natural language. The slash menu just confirms they're loaded.

---

## Step 6 — Ask your first question

In Copilot Chat (Agent mode), type:

```
What's my Upwind cloud risk posture right now?
```

You should see:

1. Copilot decides to call `Upwind_Cloud_Risk_Posture_Summary`.
2. A tool-call panel expands showing the tool name + parameters.
3. The result returns 8–12 lines of executive narrative.
4. Copilot synthesizes a plain-English summary on top.

[Full example transcript on the next page.](05-example-vscode-session.md)

---

## Optional: scope the MCP server to specific workspaces

If you want Upwind tools available in **every** VS Code workspace (not just one), put the config in the user-level MCP file instead:

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/Code/User/mcp.json` |
| Linux | `~/.config/Code/User/mcp.json` |
| Windows | `%APPDATA%\Code\User\mcp.json` |

Same JSON shape as `.vscode/mcp.json`.

---

## Optional: a second MCP server for cross-vendor scenarios

You can register multiple servers side-by-side. A common pattern:

```json
{
  "servers": {
    "sentinel-upwind": {
      "type": "http",
      "url": "https://<your-tenant>.sentinel.microsoft.com/mcp",
      "headers": { "Authorization": "Bearer ${input:sentinel_token}" }
    },
    "defender-xdr": {
      "type": "http",
      "url": "https://api.security.microsoft.com/mcp",
      "headers": { "Authorization": "Bearer ${input:defender_token}" }
    }
  },
  "inputs": [
    { "id": "sentinel_token", "type": "promptString", "password": true },
    { "id": "defender_token", "type": "promptString", "password": true }
  ]
}
```

Copilot will pick the right server's tool based on your question. Cross-vendor agentic SOC, in a single chat.

---

→ Next: [Example VS Code session — full transcript](05-example-vscode-session.md)
