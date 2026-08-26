# FAQ

**Do I need to install or host anything?**
No. Adsroid MCP is a hosted service at `https://mcp.adsroid.com/mcp`. You connect your MCP client to that URL — there's no server to run yourself.

**Which AI assistants work with Adsroid MCP?**
Any MCP-compatible client: Claude.ai, Claude Desktop, Claude Code, and other clients that support remote MCP connectors over the standard OAuth flow.

**Do I need a separate connection per ad platform?**
No. One connection to `mcp.adsroid.com/mcp` gives your assistant access to every platform tied to your Adsroid organization — Google Ads, Meta Ads, and the rest — through the same session.

**Can it actually make changes to my campaigns, or is it read-only?**
Both. Adsroid MCP exposes read-only Analyze tools alongside Manage and Build tools that change live campaigns, budgets, and ads. Whether a specific action requires your explicit confirmation before executing depends on your MCP client's own behavior — well-behaved clients will state the exact change before applying it.

**Is my account data stored anywhere?**
No. Every tool call is a live request to the official platform APIs; nothing is cached or retained between calls. See [Security & data](./guides/security-and-data.md).

**Can I use this for multiple clients if I run an agency?**
Yes — this is a core use case. See [Multi-account & agencies](./guides/multi-account-and-agencies.md).

**What if a platform I need isn't supported yet?**
Microsoft Ads, TikTok Ads, LinkedIn Ads, and Ad Radar are on the roadmap. Check [adsroid.com/mcp](https://adsroid.com/mcp) for current availability.

**Is this the same as the Adsroid API?**
They're related but distinct. The [Adsroid API](https://github.com/Adsroid/adsroid-api) is a general-purpose REST API meant for custom integrations, automations, and platforms like Make or Zapier. Adsroid MCP is purpose-built for AI assistants that speak the Model Context Protocol, with tool definitions, schemas, and an OAuth flow designed for that use case.

**Is Adsroid MCP free?**
Access is included with an Adsroid account; usage is metered by credits depending on your plan. See [adsroid.com/pricing](https://adsroid.com/pricing).

**Where do I report a bug or request a feature?**
This repository is documentation only — for support, use [adsroid.com/contact](https://adsroid.com/contact/).
