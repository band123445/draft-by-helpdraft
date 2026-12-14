---
name: business-overview
description: Show the person how their business is doing today or this week from HelpDraft (schedule, payments to recover, decisions and conversations waiting, key numbers). Use when they ask "how is my business doing", "what is happening today", "what needs my attention" or "jak wygląda sytuacja w firmie".
---

# Business overview

The person runs or works in a business that uses HelpDraft and wants a quick picture of it.

1. Call `draft_brief` with `horizon` set to `today` for questions about today, or `week` otherwise. Pass `locale` `pl`
   when the person writes in Polish, `en` otherwise.
2. Present the result as a short briefing: first what needs a decision or action, then the schedule, then payments to
   recover, then the key numbers. Keep Draft's facts as they are; do not add numbers that are not in the result.
3. Keep the HelpDraft links next to the facts they belong to, so the person can open the right place in one click.
4. Offer one natural next step, for example asking Draft about one item (`draft_ask`) or handing Draft a task
   (`draft_task_propose`).

If the tool says this connection has no company role, tell the person they can reconnect Draft by HelpDraft and choose
the company role, if their HelpDraft account has it.
