---
name: stock-count-update
description: Record a stock count or add a hand-managed location in ReplenishRadar. Use when the seller says they counted a product, wants to set or correct the quantity at a warehouse or 3PL, asks to add a new warehouse, 3PL or other location they manage by hand, says the stock number at a location is wrong, or says units were damaged, lost, returned or found.
---

# Stock count update

Sets how many units of a product are on hand at a location the seller manages by hand, and adds such a location when it does not exist yet. Stock at Shopify and Amazon is synced from the channel and is not changed here.

Setting a count overwrites the stored number. A sale recorded since the count can be lost, so the steps below are not optional.

## Counting a shelf or a whole location

When the seller wants to count many products, count a shelf, or do a stocktake or cycle count, point them to **Stock counts** in the ReplenishRadar app instead of setting numbers here one by one. There, counters scan with a phone camera or scanner, a manager reviews each difference before anything changes, and approving sets the counted quantities in ReplenishRadar and, at a Shopify location, in Shopify. To see how a count is going, call `rr_list_stock_counts`, and `rr_get_stock_count` with its `count_id` for what was counted. If `expected_visible` is false, the count is blind and whoever set up this connection is not a manager: say the expected figures are hidden, not missing. To open one, call `rr_start_stock_count` with the location, and the `skus` if only some products are to be counted. Give the seller the `page`, and name anything in `left_out`. Approving a count is done by a manager in the app. To stop a count that is no longer wanted, call `rr_cancel_stock_count` with the `reason`, first without `save`; if `already_in_stock` lists anything, say that those lines changed stock and stay changed. Use the steps below for a single correction the seller states.

## Units damaged, lost, returned or found

When the seller says how many units changed and why, not what the new total is, call `rr_prepare_stock_correction` with the `units` (below zero for damaged or lost) and the `reason`. No stock changes until a manager confirms it: say so, and give the seller the `review_url`. Never work out a new total and set that instead.

A shelf code is set with `rr_set_product_bin`, and a wrong lot code or expiry date on goods already received is corrected with `rr_correct_receipt_lot`.

## Setting a count

1. **See the change first.** Call `rr_set_stock_at_location` with the `sku`, the location, the new `quantity` and `preview` true. It saves nothing and gives the count stored now and what it would become, or the reason it would be refused.
2. **Show the change and wait for a yes.** Say it in one line: "Warehouse A has 140 of BLUE-MUG-12 on record. Set it to 96?" A sale recorded since the seller counted can be lost when the number is overwritten, so if the count is not from today, say so and ask whether the number is still right.
3. **Set it.** Call `rr_set_stock_at_location` with the `sku`, the `quantity` and either the `location_id` or the `location_name`. Leave `preview` out this time. The quantity is the new total on hand, not an amount to add or remove.
4. **Confirm from the source.** Call `rr_get_inventory_position` again and report the stored number.

For several products, repeat the steps for each one. Show the whole list of changes once, get one yes, then set them one at a time and report any that were refused.

## Undoing a count an assistant set

When the seller says a number an assistant set was wrong and wants the old one back, undo it instead of setting a figure by hand:

1. Call `rr_list_assistant_changes` with `kind` `stock_set` and find the row. Its `can_undo` must be true.
2. Say what will happen and wait for a yes. The undo takes back that count's own difference, so units received or shipped since are kept.
3. Call `rr_undo_assistant_change` with the row's `id` as `change_id`, and report the number it returns.

It is refused when the stock was counted, confirmed or synced again since. Then ask the seller for the right number and set it with the steps above.

## When the call is refused

- A location synced from a sales channel, or one that is inactive, is refused. Only hand-managed locations take a count. Tell the seller the channel's own number is what ReplenishRadar shows there.
- A `location_name` matches hand-managed locations only. If nothing matches, list the places with `rr_list_locations` and ask which one they mean.
- It is refused while a live collection holds the stock. Tell the seller to try again once that finishes.
- If the connection cannot make changes, tell the seller they can reconnect ReplenishRadar and tick "make changes" on the sign-in screen. Do not retry the write.

## Adding a location

Only when the seller asks for a new one:

1. Ask for the `name` and the kind of place it is. The `type` is one of the values the tool lists, for example `warehouse`. An address is optional: `city`, `state`, `postal_code`, `country`.
2. Call `rr_create_location`. It adds the location and changes no stock. It fails if an active location already has that name; offer to use the existing one.
3. Set `is_default` only when the seller says this should be their default hand-managed location.

A new location starts with no stock. Set counts for it with the steps above.

A location the seller no longer uses is switched off with `rr_set_location_active` and `active` false, first without `save`. It is refused while the place holds units or is on an open order, transfer or count: read out `in_the_way`, and never set stock to zero to get past it. `active` true switches it back on.

## Rules that keep the answer honest

- Never work out the new quantity yourself from sales or receipts. The number comes from the seller's count.
- Never set a count to fix a number that looks wrong without asking. A wrong-looking number is more often a sync problem: use the data-health-check skill first.
