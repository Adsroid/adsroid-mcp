# Getting Started

Adsroid MCP is a hosted service — there's nothing to install or deploy. Connecting it to your AI assistant takes about two minutes.

## 1. Create an Adsroid account

Sign up at [app.adsroid.com/register](https://app.adsroid.com/register) and connect at least one advertising account (Google Ads or Meta Ads to start).

## 2. Get your API key

In [app.adsroid.com → Settings](https://app.adsroid.com/settings), generate an API key. You'll also find your Organization ID on the same page — you'll need both.

## 3. Add the connector to your MCP client

The endpoint is the same for every client:

```
https://mcp.adsroid.com/mcp
```

**Claude.ai / Claude Desktop / Claude Code:** Settings → Connectors → Add connector → paste the endpoint URL.

**Other MCP-compatible clients:** add `https://mcp.adsroid.com/mcp` as a remote MCP server following your client's standard connector setup.

## 4. Authorize

Your client will open the Adsroid sign-in page. Enter your API key and Organization ID. Adsroid MCP uses a standard OAuth 2.0 authorization code flow with PKCE — your client handles the token exchange automatically, and you won't need to touch tokens directly.

## 5. Start a conversation

Once connected, just talk to your assistant naturally:

- "Give me last week's performance across all my Google Ads campaigns."
- "Which of my Meta ad sets are spending without converting?"
- "Build a new Search campaign for [product], targeting [audience], with a €50/day budget."

If you manage more than one account, your assistant will ask which project/client you mean the first time it's ambiguous, then remember your choice for the rest of the conversation.

## Troubleshooting

- **Tools not showing up after connecting:** most MCP clients cache the tool list per session — refresh or start a new conversation rather than reconnecting the connector.
- **"Which account?" every time:** make sure you're referring to the client/account by the name you gave it in Adsroid, or ask your assistant to list your projects first.
- **Authorization fails:** double check your API key and Organization ID from [app.adsroid.com/settings](https://app.adsroid.com/settings) — both are required.

Next: [Multi-account & agencies](./multi-account-and-agencies.md) · [Security & data](./security-and-data.md)
