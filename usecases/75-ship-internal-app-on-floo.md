# Ship an Internal App on Floo

## Introduction

An OpenClaw agent builds a small internal web app, deploys it to production on Floo, and keeps it running there: hosting, Postgres, sign-in, scheduled jobs, and storage are handled by Floo and managed by the agent through Floo's remote MCP server instead of a hand-maintained server.

**Why it matters**: Internal tools usually stall between a working local prototype and a deployed app someone else can open. Connecting the agent to Floo closes that last mile, so the person who asked for the tool gets a live URL, not a folder of code.

**Real-world example**: A team asks for a simple order-status tracker. The agent builds the app, creates it on Floo with a managed Postgres database, deploys it, adds a nightly scheduled job that refreshes the order data, and sends back the production URL.

## Skills You Need

| Skill | Source | Purpose |
|-------|--------|---------|
| `floo` | [Floo MCP docs](https://getfloo.com/docs/guides/mcp) | Create, deploy, and manage apps on Floo through its MCP server |
| `cron` | Built-in | Trigger the app's recurring refresh job |
| `telegram` | Built-in | Send the live URL and deploy status to the human |

## How to Setup

### 1. Get a Floo API Key

Create a Floo account and copy your API key, then export it for the agent:

```bash
export FLOO_KEY="your_floo_api_key"
```

Floo offers a 7-day free trial.

### 2. Connect OpenClaw to the Floo MCP Server

Add Floo as a remote MCP server (Streamable HTTP, bearer auth):

```json
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

This gives the agent Floo's 40 platform tools for hosting, Postgres, auth, scheduled jobs, storage, secrets, and logs. Full setup: https://getfloo.com/docs/guides/mcp

### 3. Prompt Template

Add to your `SKILL.md`:

```markdown
## Ship an Internal App on Floo

When I ask for an internal tool:
1. Build the smallest working version of the app first
2. Use the Floo MCP tools to create the app and a managed Postgres database if it needs one
3. Set any secrets I name as Floo environment variables, never in code
4. Deploy to Floo and check the deploy logs until the app is live
5. If the tool needs recurring work, add a Floo scheduled job for it
6. Send me the production URL and a one-line summary of what is running
7. If a deploy fails, read the logs, fix the cause, and redeploy once before asking me
```

## Success Metrics

- [ ] App reachable at its Floo production URL
- [ ] Data persists in Floo managed Postgres across deploys
- [ ] Scheduled job runs on schedule without manual triggers
- [ ] Human receives the live URL without touching a server or deploy pipeline

---

*Credit: Floo (getfloo.com) - Floo MCP integration*
