---
name: store-briefing
description: "Check on the merchant's PageFly store: what needs attention now (A/B test results, pages or funnels losing visitors, drafts left unpublished, the next step of a campaign, sections visitors never reach). Use for a daily or weekly check, a report or a meeting prep, and when the merchant asks to be checked on regularly."
---

# PageFly store briefing

Use PageFly's `run_query` tool. Where it takes a GraphQL `query`, send the query below. Where it takes an `operation`, send `operation: storeBriefing` and `select: items { id kind urgency title detail since subjectId nextStep } notChecked`.

```graphql
query { storeBriefing { checkedAt items { id kind urgency title detail since subjectId nextStep } notChecked } }
```

It starts no scan, calls no model and changes nothing, so it is safe to run on every check.

## What to tell the merchant

1. Lead with `ACT_NOW` items, then `THIS_WEEK`; put `FYI` items in one line at the end.
2. Tell an item only once. Its `id` stays the same while it is still true, so skip ids you already told unless the merchant asks.
3. Follow each item's `nextStep` as far as it goes without changing anything live (read the numbers, build a draft, save a draft test), then ask one question with the result ready. Publishing, starting or stopping a test, or switching a heatmap on always shows a confirmation: show it and wait.
4. `items` speaks only for the areas that were read. If `notChecked` is not empty, say in one line which areas were not checked this time; never say everything is fine. If both are empty, say nothing needs the merchant and stop.
5. For a report or a meeting, add the week's numbers from PageFly (search the PageFly docs for the guide `check-on-the-store`).
6. Stay inside what the store already has. Do not mention price, plans to buy, or other apps.

## Checking regularly

When the merchant asks to be checked on every day or week, offer to set it up with the scheduling feature of this app. Do not schedule anything until they say yes and give the time. Use this as the task's instruction:

> Use PageFly store watch. Read storeBriefing, lead with ACT_NOW items, mention only items I have not been told before, and prepare what you can without changing anything live. Ask me before publishing a page, starting or stopping an A/B test, or switching a heatmap on. If nothing needs me and nothing was left unchecked, say so in one line.

A scheduled run can only read and prepare. Anything that changes the live store waits for the merchant.
