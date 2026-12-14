---
name: my-schedule
description: Show a practitioner their own visits and free windows from HelpDraft, for example "which visits do I have this week", "when am I free on Thursday", "kiedy mam wolne okna". Use when the person works with clients in a business on HelpDraft and asks about their own calendar.
---

# My visits and free windows

1. For visits, call `own_visits_read` with `date_from` and `date_to` (local dates, at most 14 days apart). Without dates
   it returns today and the next 6 days.
2. For free time, call `own_free_windows_read` with one `date` (default today). For several days, call it once per day.
3. Present visits as a compact list per day (time, length, status, place or online). Clients appear only as stable
   labels: do not guess names or details, and do not ask Draft for clinical content.
4. If a source is reported as unavailable, say so instead of assuming the person is free.
5. To change a visit or working hours, send the person to HelpDraft; these tools only read.

If the tool says this connection has no practitioner role, tell the person they can reconnect Draft by HelpDraft and
choose the practitioner role, if their HelpDraft account has it.
