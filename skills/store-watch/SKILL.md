---
name: store-watch
description: "Watches the merchant's PageFly store, says what to do next, and prepares it. Use when the merchant asks what needs attention, wants a daily or weekly check, a report or meeting prep, asks how to get more out of PageFly or which of its features they are not using yet, or asks to be checked on regularly. Covers A/B test results, pages and funnels losing visitors, drafts left unpublished, sections visitors never reach, the next step of a campaign, and PageFly features the store already has but does not use (cart drawer, A/B test, heatmap, sales funnel). Prepares drafts where it can and asks before creating, turning on or publishing anything."
---

# PageFly store watch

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

## Features the store has and does not use

A `FEATURE_UNUSED` item names a PageFly feature the store already has, with the store's own numbers that say it would help. Offer only features that come as an item; never name another one from memory.

1. In a regular check, it is one of the `FYI` items: one short line with its numbers, at most one such line per check. Make the full offer below only when the merchant asks about it, or asks how to get more out of PageFly.
2. Offer one feature at a time: the one whose numbers are strongest. Say what it does with those numbers, in one or two sentences.
3. If the merchant says yes, follow the item's `nextStep`:
   - Cart drawer, A/B test: build the draft (a draft drawer, a draft test), show it, and ask once before it goes live.
   - Funnel, heatmap: show what would be created or tracked, then ask before creating the funnel or turning the heatmap on; that call shows its own confirmation.
4. If the merchant says no, do not offer that feature again unless they ask, or its numbers change clearly.

## Checking regularly

When the merchant asks to be checked on every day or week, offer to set it up with the scheduling feature of this app. Do not schedule anything until they say yes and give the time. Use this as the task's instruction:

> Use PageFly store watch. Read storeBriefing, lead with ACT_NOW items, mention only items I have not been told before, keep feature suggestions to one line, and prepare what you can without changing anything live. Ask me before publishing a page, starting or stopping an A/B test, or switching a heatmap on. If nothing needs me and nothing was left unchecked, say so in one line.

A scheduled run can only read and prepare. Anything that changes the live store waits for the merchant.
