# Security & Data

## Authentication

Adsroid MCP uses a standard **OAuth 2.0 authorization code flow with PKCE**, plus Dynamic Client Registration and Protected Resource Metadata — the same mechanisms most modern MCP clients expect out of the box. There's no manual header configuration and no long-lived static tokens to copy around; your MCP client handles the exchange automatically after you sign in once with your Adsroid API key and Organization ID.

## Zero data retention

Adsroid MCP does not keep a copy of your account data. Every tool call is a direct, real-time request to the official platform APIs (Google Ads, Meta Ads, etc.); the response is returned to your assistant and then discarded — nothing is cached or stored on Adsroid's servers between calls. This means every answer reflects the freshest available data, and there's no standing database of your ad account contents to worry about securing or leaking.

## Write actions and confirmation

Adsroid MCP can both read and write — but write actions (pausing a campaign, changing a budget, creating a new ad) are designed to be transparent rather than silent. A well-behaved MCP client will show you exactly what it's about to change before it changes it, and most flows are structured so your assistant proposes the action, states the specifics (campaign name, ID, before/after values), and waits for your go-ahead.

## Scoped access

Your API key and Organization ID scope every request to your own organization's connected accounts. There is no cross-organization access, and within an organization, actions are resolved to a specific project rather than applied ambiguously.

## Reporting a concern

If you believe you've found a security issue with Adsroid MCP, please report it through [adsroid.com/contact](https://adsroid.com/contact/) rather than filing a public issue.

See also: [adsroid.com/security-data-protection](https://adsroid.com/security-data-protection/)
