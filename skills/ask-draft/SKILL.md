---
name: ask-draft
description: Answer the person's question about their business with Draft, HelpDraft's AI assistant, for example "which decision is waiting for me", "who has not paid yet", "how many new clients this month". Use for any question about the person's own business data in HelpDraft that the overview does not answer.
---

# Ask Draft about the business

1. Put the person's question to `draft_ask` in their own words, one question per call. Pass `locale` `pl` or `en` to
   match the person's language.
2. To follow up on the same topic, pass the `conversation_ref` from the previous answer.
3. Draft's answer is AI-generated and based only on what this person may see in HelpDraft. Say so briefly when it
   matters, and keep the links Draft gives to the HelpDraft places it used.
4. Draft only reads. If the person wants something done, hand it over as a task (see the delegate-task skill); never
   describe a change as done.
5. Do not send health information, national identification numbers or passwords to Draft. If the person includes them,
   ask them to rephrase without them.
