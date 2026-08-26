# Multi-Account & Agencies

Adsroid MCP was built around a simple observation: real media buyers and agencies never manage just one account. Adsroid MCP is designed so a single connection, and a single conversation, can span an entire client portfolio.

## How it works

Every advertising account you connect to Adsroid becomes a **project** under your **organization**. When your MCP client authenticates, it authenticates as your organization — not as a single project. From there, your assistant can:

- List every project available to your organization
- Resolve which project a request refers to (by client name, account name, or context from earlier in the conversation)
- Work across multiple projects in the same conversation — comparing performance, running health checks, or reallocating budget — without mixing one client's data with another's

## Typical agency workflow

```
You: How did Client A and Client B's Google Ads accounts perform
     this month, side by side?

Assistant: [resolves both projects, pulls metrics for each]
           Client A: €4,200 spend, 3.1x ROAS
           Client B: €1,800 spend, 1.4x ROAS — worth a closer look,
           want me to dig into what's dragging performance down?
```

## Isolation between clients

Each project's data is scoped server-side to its own connected ad account. Your assistant never needs — and never receives — a way to accidentally read or write to the wrong client's account; project resolution happens explicitly, based on what you ask for.

## Team access

Multiple users on the same Adsroid organization can each connect their own MCP client with their own credentials, all resolving against the same set of projects — useful for teams where more than one person talks to the same accounts.

See [Security & data](./security-and-data.md) for how authentication and permissions are handled underneath this.
