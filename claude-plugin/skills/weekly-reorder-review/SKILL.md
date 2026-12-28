---
name: weekly-reorder-review
description: Plan what to reorder from suppliers using ReplenishRadar. Use when the seller asks what to reorder or restock, what to buy this week, which purchase orders to place, or wants a reorder plan grouped by supplier.
---

# Weekly reorder review

Builds a reorder plan from the seller's own ReplenishRadar data: what is about to run out, what ReplenishRadar suggests buying, and what is already on order, grouped by supplier. Reading changes nothing. Creating draft orders is a separate step the seller asks for.

## Steps

1. **Check the data is current.** Call `rr_get_data_freshness`. If `primary_concern` says sync, stock or demand is stale, say so in one line at the top of the answer and keep going: a stale plan is still useful when it is labelled. If a store looks disconnected, follow the data-health-check skill after the plan.
2. **Find what is at risk.** Call `rr_list_stockout_risks`, first with `risk_level` set to `critical`, then `high`. Page with `cursor` while `has_more` is true. For each product keep the SKU, days until stockout, daily sales rate and the `qty` in `planned_order`.
   - A product with `name_review_hold` and no `planned_order` has an order waiting on a supplier name review in ReplenishRadar. Report it as "order on hold for review", never as "no order needed".
   - This list leaves out products with too little sales history and products paused or discontinued. An empty list does not mean stock is healthy.
3. **Get the suggested orders.** Call `rr_list_suggested_purchase_orders` (page through all of it). These are ReplenishRadar's suggestions built from risk, demand and supplier reliability. Use their quantities rather than computing your own.
4. **Subtract what is already coming.** Call `rr_list_purchase_orders` with `status` set to `draft,sent`. If an at-risk product is already on an open order, show that order's number and status beside it instead of suggesting it again.
5. **Check for planned events.** Call `rr_list_sales_events`. When a promotion the seller has mentioned is not there, say the plan does not count it, and offer to save it with `rr_save_sales_event`.
6. **Add supplier context.** Call `rr_list_suppliers` for lead times. A product whose days until stockout is shorter than its supplier's lead time will run out before a new order can arrive: flag it.

## The answer

Group by supplier. For each supplier give a short table: product (name and SKU), days until stockout, suggested quantity, and anything already on order. Put the products that will run out before the lead time first. End with one line on how current the data is.

Keep money out of the answer unless the seller asks for it. When they ask whether a supplier has become more expensive, call `rr_list_supplier_price_increases`, and ask about any row with `check_units` before calling it an increase. Cost and revenue figures appear only when the connection was approved with costs included.

## Changing how a product is planned

Only when the seller asks:

- Safety stock, days between orders, or no more reorders for one product: `rr_set_product_planning` with `preview` true. Show the earlier and new values, get a yes, then send it again without `preview`.
- Pausing or discontinuing products: `rr_set_product_status`. Without `save` it only shows what would happen. Read out anything under `refused` or `still_excluded`.
- An event that should no longer raise demand: `rr_remove_sales_event`.
- When one of these is refused because a supplier's orders send themselves, say that a person has to make that change in ReplenishRadar. Do not look for another way to make it.

## Turning the plan into orders

Only when the seller asks:

- To create a draft order for a supplier, call `rr_create_purchase_order` with the supplier's `vendor_id`, a `destination_location_id`, and `items` of `{sku, quantity, unit_cost}`. If you do not know the receiving location or a unit cost, ask; do not invent one. Call it with `preview` true first and show the seller the lines, the total and any warnings; that saves nothing. The order is created as a draft and nothing goes to the supplier.
- If the plan came from prepared replenishment work (`rr_list_recommendations`), use `rr_preview_recommendation` and then `rr_create_draft_from_recommendation` instead, so the draft stays tied to that work. Pass the `updated_at` from the preview as `expected_updated_at` and a fresh value of your choosing as `idempotency_key`. The recommendation-follow-through skill has the full routine, including what to do when a call is refused.
- Sending an order to a supplier is a separate step. See the purchase-order-follow-through skill.

If a write is refused because the connection cannot make changes, tell the seller they can reconnect ReplenishRadar and tick "make changes" on the sign-in screen. Do not retry the write.
