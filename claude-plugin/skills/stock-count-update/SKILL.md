---
name: stock-count-update
description: Record a stock count or add a hand-managed location in ReplenishRadar. Use when the seller says they counted a product, wants to set or correct the quantity at a warehouse or 3PL, asks to add a new warehouse, 3PL or other location they manage by hand, says the stock number at a location is wrong, or says units were damaged, lost, returned or found.
---

# Stock count update

Takes a count or a correction for a product at a location the seller manages by hand, and adds such a location when it does not exist yet. Stock at Shopify and Amazon is synced from the channel and is not changed here.

Nothing here changes stock by itself. A count or a correction is prepared, and a manager confirms it in ReplenishRadar on the Stock counts page. Always say that, and give the seller the `review_url`.

## Counting a shelf or a whole location

When the seller wants to count many products, count a shelf, or do a stocktake or cycle count, point them to **Stock counts** in the ReplenishRadar app instead of giving numbers here one by one. There, counters scan with a phone camera or scanner, a manager reviews each difference before anything changes, and approving sets the counted quantities in ReplenishRadar and, at a Shopify location, in Shopify. To see how a count is going, call `rr_list_stock_counts`, and `rr_get_stock_count` with its `count_id` for what was counted. If `expected_visible` is false, the count is blind and whoever set up this connection is not a manager: say the expected figures are hidden, not missing. To open one, call `rr_start_stock_count` with the location, and the `skus` if only some products are to be counted. Give the seller the `page`, and name anything in `left_out`. Approving a count is done by a manager in the app. To stop a count that is no longer wanted, call `rr_cancel_stock_count` with the `reason`, first without `save`; if `already_in_stock` lists anything, say that those lines changed stock and stay changed. Use the steps below for a single product the seller states.

## Units damaged, lost, returned or found

When the seller says how many units changed and why, not what the new total is, call `rr_prepare_stock_correction` with the `units` (below zero for damaged or lost) and the `reason`. No stock changes until a manager confirms it: say so, and give the seller the `review_url`. Never work out a new total and give that instead.

A shelf code is set with `rr_set_product_bin`, and a wrong lot code or expiry date on goods already received is corrected with `rr_correct_receipt_lot`.

## A total the seller counted

1. **See it first.** Call `rr_set_stock_at_location` with the `sku`, the location, the counted `quantity` and `preview` true. It saves nothing and shows what ReplenishRadar holds now and the correction that would be prepared, or the reason it would be refused.
2. **Show it and wait for a yes.** Say it in one line: "Warehouse A has 140 of BLUE-MUG-12 on record and you counted 96. Prepare a correction of 44 fewer for a manager to confirm?" The difference is worked out from what is on record now, so if the count is not from just now, say so and ask whether anything sold or arrived since: those units would be put back or taken off again.
3. **Prepare it.** Call `rr_set_stock_at_location` with the `sku`, the `quantity` and either the `location_id` or the `location_name`. Leave `preview` out this time. The quantity is the total counted, not an amount to add or remove.
4. **Say where it stands.** No stock has changed. A manager confirms or discards the correction on the Stock counts page: give the seller the `review_url`. What sells or arrives after this point is kept, because the difference is applied, not the total.

If the total matches what ReplenishRadar holds, nothing is prepared: say the number already agrees.

For several products, repeat the steps for each one. Show the whole list once, get one yes, then prepare them one at a time and report any that were refused.

## A number an assistant set in the past

A stock figure an assistant set directly, before counts needed a manager's confirmation, is put back by a manager in ReplenishRadar: Settings, Apps and AI, "What assistants changed". Do not call `rr_undo_assistant_change` for it: it is refused. If the seller only wants the number corrected, take a new count with the steps above.

## When the call is refused

- A location synced from a sales channel, or one that is inactive, is refused, and so is a WFS, in-transit or inbound location: the seller sets that stock in ReplenishRadar. Only hand-managed warehouses and 3PLs take a count. Tell the seller the channel's own number is what ReplenishRadar shows there.
- A `location_name` matches hand-managed locations only. If nothing matches, list the places with `rr_list_locations` and ask which one they mean.
- It is refused while another correction for the product is waiting at that location. A manager confirms or discards that one first; then give the count again.
- It is refused while a live collection holds the stock. Tell the seller to try again once that finishes.
- If the connection cannot make changes, tell the seller they can reconnect ReplenishRadar and tick "make changes" on the sign-in screen. Do not retry the write.

## Adding a location

Only when the seller asks for a new one:

1. Ask for the `name` and the kind of place it is. The `type` is one of the values the tool lists, for example `warehouse`. An address is optional: `city`, `state`, `postal_code`, `country`.
2. Call `rr_create_location`. It adds the location and changes no stock. It fails if an active location already has that name; offer to use the existing one.
3. Set `is_default` only when the seller says this should be their default hand-managed location.

A new location starts with no stock. Give its counts with the steps above; a manager confirms them.

A location the seller no longer uses is switched off with `rr_set_location_active` and `active` false, first without `save`. It is refused while the place holds units or is on an open order, transfer or count: read out `in_the_way`, and never prepare a count of zero to get past it. `active` true switches it back on.

## Rules that keep the answer honest

- Never work out the counted quantity yourself from sales or receipts. The number comes from the seller's count.
- Never say stock was changed. It was prepared, and a manager confirms it.
- Never prepare a count to fix a number that looks wrong without asking. A wrong-looking number is more often a sync problem: use the data-health-check skill first.
