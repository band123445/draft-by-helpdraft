# Draft by HelpDraft

A plugin for Claude that connects your chat to your own [HelpDraft](https://helpdraft.com) account and to Draft, the
business's AI assistant in HelpDraft.

- **Business overview**: how the business is doing today or this week.
- **Ask Draft**: any question about your business, answered from what you may see in HelpDraft.
- **Delegate a task**: hand Draft a task; it runs only after a person approves it in HelpDraft.
- **My schedule** (practitioners): your own visits and free windows.
- **My bookings** (clients): your own bookings at a business that uses HelpDraft.

## What is inside

| Path | Content |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.mcp.json` | The Draft MCP server: `https://platform.helpdraft.com/mcp` (remote, OAuth) |
| `skills/*/SKILL.md` | Five skills: business-overview, ask-draft, delegate-task, my-schedule, my-bookings |

## Connecting

On first use Claude opens HelpDraft's sign-in page. Sign in, choose the business and the roles the assistant may act in
(company, practitioner, client; only the roles your account has), and select **Connect**. You can turn the connection
off at any time at `https://platform.helpdraft.com/draft/connections` or in Claude.

## Tools of the Draft server

| Tool | Role | Kind |
|---|---|---|
| `draft_brief` | company | read |
| `draft_ask` | company | read |
| `draft_task_propose` | company | write (proposal only; approval in HelpDraft) |
| `draft_task_status` | company | read |
| `draft_task_reply` | company | write (never approves) |
| `own_visits_read` | practitioner | read |
| `own_free_windows_read` | practitioner | read |
| `own_bookings_read` | client | read |

The assistant never approves a plan, never takes payments and never asks for passwords. Health data and the practice
vault are never returned.

## Support

`hello@helpdraft.com` · Privacy: `https://helpdraft.com/privacy` · Terms: `https://helpdraft.com/terms`

HelpDraft is operated by Insight Frame P.S.A., Lublin, Poland.
