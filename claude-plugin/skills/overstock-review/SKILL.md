---
name: overstock-review
description: Find slow-moving, overstocked and dead stock in ReplenishRadar and the money tied up in it. Use when the seller asks what is not selling, what to stop reordering, where cash is tied up in inventory, what to discount or liquidate, or what the inventory is worth.
---

# Overstock review

Finds stock that is not earning its keep. Read-only.

## Steps

1. Call `rr_list_slow_movers` with `days` set to 90 (the maximum) unless the seller asks for a shorter window. Page with `cursor` while `has_more` is true. Each product has stock on hand, units sold and a `dead_stock` flag: true means held stock with no sale in 12 months; null means the sales history is too short to tell.
2. Call `rr_list_top_sellers` with the same window, so the answer can contrast what sells against what sits.
3. Call `rr_get_inventory_value` for total units and value held.
4. If the seller sells through Amazon, call `rr_list_amazon_storage` for units about to pass 180 days there and what ReplenishRadar advises. Say how old the report is from `report_date`. For stock already being pulled back, call `rr_list_amazon_removals`.
5. If the seller asks about damaged or held units, call `rr_list_held_stock`. They are not in stock on hand, so add them as a separate line.
6. For any product the seller is considering dropping, check `rr_list_suggested_purchase_orders` and `rr_list_recommendations` with its SKU. If ReplenishRadar is still suggesting a reorder for a slow mover, point that out.

## What it was worth on a past day

For year-end or taxes, call `rr_get_inventory_value` with `as_of`. A day's record is taken as that day starts, so for the close of December 31 ask for January 1. Give the day in `recorded_date`, which can be earlier than the day asked for. When it is null, nothing was kept for that time: say so, and do not work a figure out from today's stock.

## The answer

Lead with the headline number: how many products have had no sale in 12 months, and, when the connection includes costs, the value at cost. Then a table of the slowest products with stock held, units sold in the window, and months of cover at the current rate (stock held divided by monthly sales; say "no sales" rather than dividing by zero).

Value and cost figures appear only when the connection was approved with costs and revenue included. If they are missing, give units and say that value needs that permission.

Suggest, do not decide: products with a `dead_stock` flag are candidates to stop reordering or clear out, but the seller knows about seasonality, new launches and bundles that the numbers cannot show.
