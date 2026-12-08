<p align="center"><img src="logo.png" width="96" height="96" alt="Referly"></p>

# Referly MCP server

The official remote [Model Context Protocol](https://modelcontextprotocol.io) server for [Referly](https://www.referly.so), affiliate program software for SaaS and ecommerce businesses.

Connect your AI assistant to your own Referly account and run your affiliate program in plain language: reports, affiliates, commissions, coupons, emails and payout preparation.

```
https://mcp.referly.so/mcp
```

This is a hosted service. There is nothing to install or run locally: add the URL to your MCP client and sign in with your Referly account.

## What you can do

- **Report:** top affiliates by revenue, program KPIs for any period, referrals, sales and commissions with filters.
- **Manage affiliates:** approve or decline applications, invite affiliates, move them between groups and commission plans.
- **Handle commissions:** review commissions on hold and approve or decline them, one at a time or in bulk.
- **Prepare payouts:** build payout batches for what's due. Payouts are never sent from chat: the batch is prepared and a person sends it from the Referly dashboard.
- **Run the program:** affiliate links, coupons and promo codes, commission plans, announcements and emails, portal settings, webhooks and tracking checks.

Example prompts:

- "Who were my top 5 affiliates last month by revenue, and how did they compare with the month before?"
- "Create an affiliate group called VIP and move my top 3 affiliates into it."
- "Prepare payouts for every affiliate who is owed commission and tell me the total."

## Connect

| Client | How |
|---|---|
| Claude (web, desktop, Cowork) | Customize → Connectors → Add custom connector → paste the URL |
| ChatGPT | Plugins → + → Add custom MCP server → paste the URL, authentication **OAuth** |
| Claude Code | `claude mcp add --transport http --scope user referly https://mcp.referly.so/mcp` |
| Codex | `codex mcp add referly --url https://mcp.referly.so/mcp` |
| Gemini CLI | `gemini mcp add --scope user --transport http referly https://mcp.referly.so/mcp` |
| Gemini CLI (extension) | `gemini extensions install https://github.com/referly-so/referly-mcp` |
| Cursor, VS Code, others | add the server to your MCP config (below) |

```json
{
  "mcpServers": {
    "referly": {
      "url": "https://mcp.referly.so/mcp"
    }
  }
}
```

Step-by-step guides for more than 25 clients: https://www.referly.so/ai

## Authentication

- **OAuth 2.1 with PKCE.** Your client opens a Referly sign-in the first time it connects. You choose which program the connection can see and which permissions it gets (`read`, `write`, `payouts:prepare`, `team`). Client ID Metadata Documents and Dynamic Client Registration are both supported.
- **Personal access token** for headless agents that cannot open a browser: create one under Settings → AI apps & MCP in Referly and send it as `Authorization: Bearer <token>`.

Revoke any connection or token from Referly at any time.

## Safety

- Bulk and destructive changes return a preview first and only run after you confirm.
- No tool moves money. Payout tools stop at a prepared batch.
- API keys, tokens and full payout account details are never returned.
- Every call is recorded in an activity log you can review in Referly.

## Details

- Transport: Streamable HTTP
- Official MCP Registry name: `so.referly/referly`
- Included on every Referly plan
- Docs: https://www.referly.so/ai/mcp
- Privacy policy: https://www.referly.so/privacy-policy
- Support: support@referly.so
