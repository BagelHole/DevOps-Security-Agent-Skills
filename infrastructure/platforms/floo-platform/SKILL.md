---
name: floo-platform
description: Build and run production web apps on Floo with managed hosting, Postgres, auth, scheduled jobs, and storage, all operated by an agent through the Floo MCP server and API. Use when deploying agent-built apps to production, provisioning managed Postgres, setting env vars and secrets, scheduling jobs, or reading deploy logs on Floo.
license: MIT
metadata:
  author: devops-skills
  version: "1.0"
---

# Floo Platform

Floo is the platform agents use to ship and run production web apps: hosting, Postgres, auth, scheduled jobs, and storage, managed through an MCP server and API instead of a dashboard or CLI.

## When to Use This Skill

Use this skill when:
- Deploying an agent-built web app or internal tool to production
- Provisioning managed Postgres for an app (including pgvector workloads)
- Managing environment variables and secrets for a deployed app
- Adding sign-in for people or agents to an app
- Scheduling recurring jobs (cron) inside an app
- Storing and serving files from an app
- Reading deploy and runtime logs to debug a production issue

## Prerequisites

- A Floo account and API key (Floo offers a 7-day free trial)
- An MCP-capable agent or client (Claude Code, Cursor, Codex, or similar)
- The API key available as the `FLOO_KEY` environment variable
- An app codebase ready to deploy (any web framework)

## Connect the MCP Server

Floo is operated through its remote MCP server (Streamable HTTP, 40 tools). Add it to your client's MCP config:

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

OAuth sign-in is also supported for clients that prefer it over a bearer key. Full setup docs: https://getfloo.com/docs/guides/mcp

Keep `FLOO_KEY` in your shell profile or secret manager, never in the repo:

```bash
export FLOO_KEY="your-floo-api-key"
```

## Quick Start

1. Connect the Floo MCP server as above and confirm the Floo tools are listed in your client.
2. Ask the agent to create an app from the current project and run a first deploy.
3. Provision Postgres for the app (see below) and let Floo inject the connection string as an env var.
4. Set any remaining secrets, then redeploy.
5. Read the deploy logs to confirm the app is live, and open the returned app URL.

## Deployments

- Deploy through the Floo MCP tools: create the app once, then deploy new revisions from the working tree or the connected repo.
- Treat each deploy as immutable: fix forward with a new deploy, or redeploy the last known-good revision to roll back.
- Check deploy status and build output in the logs before declaring a release done (see Logs).
- Keep build and start commands in the project itself (package scripts, Dockerfile, or framework defaults) so deploys are reproducible from a clean checkout.

## Environment Variables and Secrets

```bash
# Pattern: one set of values per app, secrets never committed
DATABASE_URL   # Injected by Floo when Postgres is provisioned
SESSION_SECRET # App secret, set through Floo, not .env in git
THIRD_PARTY_API_KEY
```

- Set env vars and secrets through the Floo MCP tools or API, scoped per app.
- Never commit secrets to the repo or bake them into the build; rotate any key that leaks.
- Keep local development values in an untracked `.env.local`, and mirror only the names (not values) in `.env.example`.
- Changing a secret requires a redeploy to take effect; plan rotations accordingly.

## Managed Postgres

- Provision Postgres for the app through Floo; the connection string is exposed to the app as `DATABASE_URL`.
- Floo Postgres supports the `pgvector` extension, so the same database can back relational data and vector search for RAG features.
- Run migrations as part of the deploy step, against the production database, after a backup.
- Use a separate database (or schema) per app; do not share one production database across unrelated apps.

```sql
-- Enable vector search on a Floo Postgres database
CREATE EXTENSION IF NOT EXISTS vector;
```

## Auth

- Floo provides sign-in for both people and agents; wire the app to it instead of hand-rolling password storage.
- Keep authorization checks in the app: an authenticated identity is not the same as permission to act.
- Protect admin and mutation routes explicitly, and test them signed-out before shipping.

## Scheduled Jobs

- Define recurring work as scheduled jobs on Floo (cron-style schedules) rather than long-lived worker processes inside the web app.
- Make jobs idempotent: retries and overlapping runs must not double-charge, double-send, or double-write.
- Log a start, success, and failure line per run so job health is visible in the app logs.

## Storage

- Use Floo storage for user uploads and generated files; do not write to the app container's local disk, which does not survive deploys.
- Store only the file reference (key or URL) in Postgres, not file contents.
- Serve private files through signed or authenticated routes, not public URLs by default.

## Logs

- Read deploy logs first when a release misbehaves: build errors surface there before runtime errors.
- Read runtime logs per app to trace requests, job runs, and crashes.
- Add structured log lines (one event per line, with IDs) in the app so log searches stay useful as traffic grows.

## Production Guardrails

- Separate secrets per app and per environment; never reuse a production key in a preview or local setup
- Back up Postgres before migrations or destructive schema changes
- Verify a deploy by opening the live URL and exercising the main flow, not just by a green build
- Keep `FLOO_KEY` scoped to the operator or agent that needs it, and rotate it on team changes
- Put scheduled jobs and webhooks behind idempotency keys where the platform supports them

## Troubleshooting

| Issue | Solution |
|-------|----------|
| MCP tools not listed | Check the server URL is `https://api.getfloo.com/mcp` and `FLOO_KEY` is set in the client's environment |
| Deploy fails | Read the deploy logs; verify build/start commands work from a clean checkout |
| Env vars missing | Confirm the vars are set on the app (not just locally) and redeploy after changing them |
| Database connection errors | Confirm Postgres is provisioned for the app and the app reads `DATABASE_URL` |
| Job not running | Check the schedule is enabled and read the app logs for the job's start line |
| File uploads lost after deploy | Move uploads to Floo storage; local container disk is ephemeral |

## Best Practices

- Let the agent operate Floo through MCP end to end: create, deploy, configure, and debug in one loop
- Keep the app portable: standard Postgres, standard env vars, no Floo-specific code paths in business logic
- Ship the smallest working version first, then iterate with real traffic and logs
- Review generated infrastructure changes (new tables, jobs, public routes) before deploying them

## Related Skills

- [vercel-deployments](../vercel-deployments/) — Alternative frontend and full-stack hosting
- [convex-backend](../convex-backend/) — Alternative managed backend
- [postgresql](../../databases/postgresql/) — PostgreSQL administration
- [github-actions](../../../devops/ci-cd/github-actions/) — Automated deployment gates
