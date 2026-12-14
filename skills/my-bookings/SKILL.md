---
name: my-bookings
description: Show a client their own bookings and booking requests at a business that uses HelpDraft, for example "is my visit confirmed", "what bookings do I have", "czy moja wizyta jest potwierdzona". Use when the person is a client of the business, not its staff.
---

# My bookings as a client

1. Call `own_bookings_read` without arguments for the most recent bookings and requests, or with `booking_ref` or
   `operation_ref` (never both) for one of them.
2. Explain each state in plain words (for example confirmed, moved, cancelled, waiting for confirmation) and give the
   HelpDraft link for each.
3. A case that returns only a link must be continued in HelpDraft; say so without guessing its details.
4. Changes, cancellations and payments happen in HelpDraft, never in the chat. Do not ask for or pass on health
   information.

If the tool says this connection has no client role, tell the person they can reconnect Draft by HelpDraft and choose
the client role at that business, if they are its client in HelpDraft.
