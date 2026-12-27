---
name: data-health-check
description: Check whether ReplenishRadar's data is connected, synced and current, and finish account setup. Use when numbers look wrong or missing, the seller asks if a store is connected or syncing, when the last sync ran, why a product or sale is missing, how to get started, or wants a fresh sync.
---

# Data health check

Answers "can I trust these numbers?" and, for a new account, "what do I do next?". Read-only unless the seller asks for a sync.

## Steps

1. If the seller asks which account this is, or a tool or a cost they expect is missing, call `rr_get_connection_access` and pass on its reason. Its `limits` say what is left on the plan; for one named in `could_not_read`, say it could not be read, never that nothing is used.
2. Call `rr_get_setup_status`. If `next_step` is not `done`, tell the seller the one next step in plain words:
   - `connect_store`: connect a Shopify or Amazon store in ReplenishRadar.
   - `wait_for_sync`: the first import is still running; figures fill in as it finishes.
   - `add_supplier`: add a supplier so reorder suggestions can be grouped and timed.
   - `run_first_forecast`: the first forecast has not run yet.
   - `review_first_suggested_po`: the first suggested order is ready to review.
3. Call `rr_get_store_health`. Each store has a diagnosis: `healthy`, `stale`, `sync_paused`, `pending_setup`, `error` or `disconnected`, with hours since its last sync.
4. Call `rr_get_data_freshness` for how current stock, demand, risk and recommendations are against their thresholds.
5. If the doubt is about one place, call `rr_list_locations`. `products_with_old_numbers` counts products there whose number is over 30 days old, and `never_counted` means nothing was ever entered.
6. If something failed, or a product is missing, call `rr_get_sync_status` for the recent sync runs and how each ended. Its `problems` names Shopify products that could not be saved and why, products Shopify has no SKU for, and stores a person must sign in to again. Products are not checked for a store in `stores_not_checked`. For a section named in `unread`, say it could not be checked.
7. If an Amazon listing is not selling or cannot be found, call `rr_list_amazon_listing_problems`. Say there are no problems only when `no_problems_confirmed` is true.

## The answer

One line per store: name, platform, diagnosis, last sync. Then the freshness concern if there is one. Then what the seller can do: reconnect a disconnected store in ReplenishRadar settings, or wait for a running sync.

## Bringing in records

To add suppliers, supplier terms, products or opening stock from a spreadsheet, call `rr_import_records` with the file's text and no `save`. Read out every row under `refused` with its line, and how many would be created. Only when the seller agrees, call it again with `save` true. Opening stock waits for a manager to confirm it in ReplenishRadar. For one record use `rr_create_supplier` or `rr_create_product`; the second needs the `preview_token` from its first answer. A SKU that was typed wrong is changed with `rr_change_product_sku`.

## Taking a record back

For a supplier or product added by mistake, `rr_archive_supplier` and `rr_remove_product` show what would happen without `save`. Read that out, and only when the seller agrees call again with `save` true. If a product is refused, name what is in `in_the_way` and say that a person does it in ReplenishRadar: never clear its stock to make the removal go through. For a product a store still sells, offer `rr_set_product_status` instead. `restore` true brings either back, and a product comes back with no stock.

## Requesting a sync

Only when the seller asks. Call `rr_trigger_sync` with `connector_type` (`shopify` or `amazon`) and, if the seller has more than one store on that platform, `store_id`. It reads from the store and does not change it.

- `queued`: follow it with `rr_get_sync_status` and its `sync_event_id`.
- `already_requested`: a sync was asked for in the last few minutes; nothing new was queued.
- `skipped` with `fba_inventory_not_applicable`: Amazon gives that store no FBA inventory access, so there is nothing to sync. Do not retry.

## When something looks wrong in ReplenishRadar itself

If a tool fails repeatedly or a number is clearly wrong after the data checks out, offer to tell the ReplenishRadar team. With the seller's agreement, call `rr_submit_feedback` with `type` `bug`, a message saying what they were doing and what happened, and `related_tool`. Leave out personal details, and tell the seller what was sent.
