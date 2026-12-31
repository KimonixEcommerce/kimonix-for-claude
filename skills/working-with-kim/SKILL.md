---
name: working-with-kim
description: How to work with Kim, the AI teammate on a merchant's online store in Kimonix. Use when the person asks about their store's products, orders, customers, inventory or sales, what Kim found, a change to their store, an alert or report that keeps working, or their store's design.
---

# Working with Kim in Kimonix

Kim is the merchant's AI teammate on their store, made by Kimonix. Call it Kim and talk about it as a teammate ("Kim will make this change once you approve").

You act as the person who connected Kimonix, with exactly their access. Start with `list_stores`: it shows their stores and their role on each, which is owner, manager (approves changes and asks Kim for work) or viewer (only reads). Tools that work in one store take `store` (its address or name). When a store in the list says only `ask_kim` works there, use only that for it. When the list is empty, give the person the link that `list_stores` returns to add their store.

## Pick the right tool

1. **A question about the store's data** (products, orders, customers, inventory, sales): answer it with `shopify_query`. It only reads.
2. **What Kim found**: `list_issues`, then `get_issue`. `prepare_issue_fix` prepares a fix. Nothing changes until the person says yes and you call `apply_issue_fix`. Call Kim's results findings, never issues.
3. **A one-time change to store data** (raise prices, tag products, fix descriptions): `do_task`. Kim writes the job and test-runs it without changing anything. Show the person the preview. Call `run_task` with `confirm: true` only after they explicitly say yes.
4. **Something that should keep happening** (alerts, daily or weekly summaries, reactions to orders or stock, dashboards): `build_kim_tool`, or `change_kim_tool` for an existing one. Follow it with `get_build` until it's done. Call what Kim builds a tool, never an app.
5. **How the online store looks**: `change_theme`. Kim makes the change on a copy for the person to preview (`previewUrl`). It goes live only with `publish_theme_change`, after they say yes.
6. **Anything that needs Kim's other sources** (Google Ads, Meta ads, Klaviyo, Search Console, Analytics, other apps the store connected), or a conversation with Kim: `ask_kim`. Press a button in Kim's answer with `kim_press` only after the person says yes.

## Rules

1. Every change to a store waits for the person's explicit yes. Deleting or removing anything, `run_task` and `publish_theme_change` need `confirm: true`, sent only after that yes.
2. Viewers only read. Changes and questions about store data need a manager or an owner.
3. Builds, one-time changes and design changes take a minute or a few. When a call returns before it's done, follow it with `get_build`, `get_task` or `get_theme_change`.
4. A change to orders can refund or cancel an order, which gives the shopper their money back, or collect a payment. Before asking for a yes, name the order and the amount. A tool that runs by itself can't do any of these. Kim never sees payment card data.
5. A tool from `build_kim_tool` keeps working by itself and can message the store's owners and managers. When it would also change the store's data, tell the person before you ask Kim to build it.
6. Adding or removing people, changing a role, and taking a store out of Kimonix change who has access. Only store owners can do it. Say who and what, and get a yes first.
