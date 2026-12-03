# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**Juno AI PM Prototype**, a feedback review console built as a Claude Design artifact:
https://claude.ai/artifact/Xq9ouVk5wrp9pm3uop1TDF

The prototype's source is saved next to this file as [`juno-prototype.dc.html`](juno-prototype.dc.html). It runs inside the Claude Design viewer, not as a standalone page.

## What it demonstrates

**The flow it proves:** Juno pulls customer feedback from three sources, groups it into categorized line items that each trace back to their sources, and a PM reviews each one before anything is shared.

The prototype is RocketShip's internal console for Juno, running on sample data. It has four views:

1. **Feedback line items.** 8 categorized items (Billing, Integrations, Onboarding, Performance, Reporting, Usability, Praise). Each one shows its mentions, sentiment, customer, ARR at stake, a draft insight, a suggested action, and the exact tickets, threads and CRM records it came from. The PM approves or rejects each item, and a progress bar tracks the review.
2. **Insights dashboard.** KPIs, mentions by category with period-over-period change, mentions by source, the sentiment mix, the trends Juno flagged, and a data-gaps panel.
3. **Draft presentation.** 4 draft slides (title, trends, recommended actions, data gaps). The actions slide fills only from line items a PM approved.
4. **Connected sources.** Customer feedback comes from JIRA support tickets, Slack resolution threads and Salesforce CRM notes. Product docs and market research add context but are never counted as feedback.

A Daily / Monthly / Quarterly / Yearly toggle rescales every view.

**Guardrails the prototype shows:**
- **Draft mode only.** Juno creates drafts. "Share draft with PM team" stays blocked until all 8 items are reviewed, and rejected items are left out.
- **No external publishing.** "Publish externally" is always blocked.
- **Every insight is traceable.** Each one links to at least one source record.
- **No invented data.** Missing values show as `[no info available]` and appear under "Missing data, not filled in by Juno". For example, FB-105 has no customer accounts and no ARR.

## Debrief

- **What worked:** _____
- **What broke / felt like a toy:** _____
- **What I'd change next pass:** _____
