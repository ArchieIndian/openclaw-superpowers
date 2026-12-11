---
name: floo
description: Deploys and runs production web apps through the Floo remote MCP server, with managed Postgres, auth, scheduled jobs, and storage. Use when the user wants an app, tool, or dashboard live on the web.
---

# Floo

Build it locally, then put it in production without leaving the agent loop.

Floo is a platform where agents build and run production web apps:
hosting, Postgres, sign-in for people and agents, scheduled jobs, file
storage, secrets, and logs, all managed through one remote MCP server.

## When to Use

- The user asks to deploy, host, or share an app, tool, or dashboard
- A prototype needs a real URL, a database, or sign-in to be useful
- A task needs a scheduled job, file storage, or a persistent backend

## Setup (First Run)

Add Floo as a remote MCP server (Streamable HTTP) in your MCP config.
Authenticate with OAuth, or with an API key from the `FLOO_KEY`
environment variable. Never hardcode the key in config or code.

```json
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp",
      "headers": { "Authorization": "Bearer ${FLOO_KEY}" }
    }
  }
}
```

If `FLOO_KEY` is not set, ask the user to create a Floo account and
key (docs: https://getfloo.com/docs/guides/mcp), then stop. Do not
invent credentials or deploy to a substitute host without asking.

## The Process

### Step 1: Confirm Scope
Agree what is being shipped, who can access it, and whether it needs
Postgres, sign-in, scheduled jobs, or storage before creating anything.

### Step 2: Create and Deploy
Use the Floo MCP tools to create the app, provision the pieces from
Step 1, set secrets as environment variables, and deploy. Prefer the
smallest working version over a complete one.

### Step 3: Verify in Production
Open the deployed URL, check the logs through Floo, and confirm the
database, auth, and any scheduled job actually work. Report the live
URL to the user only after this check passes.

### Step 4: Iterate
Make changes locally, redeploy through the same MCP tools, and
re-verify. Keep a short note of the app name and URL in memory so
later sessions update the same app instead of creating duplicates.

## Key Principles

- Confirm with the user before deploys that change a live app, delete
  data, or expose something publicly that was private
- Secrets go in Floo environment variables, never in committed code
- A deploy is not done until the production URL and logs are checked
- Prefer managed Postgres, auth, cron, and storage over hand-rolled
  equivalents the agent then has to maintain
