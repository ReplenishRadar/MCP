# @replenishradar/mcp-server

Connect AI agents to live [ReplenishRadar](https://replenishradar.com) inventory data. Works with Claude Desktop, OpenClaw, and any MCP-compatible client.

## Setup

1. Get your API key from **ReplenishRadar > Settings > Apps and AI**, under API keys.
2. Add this server to your MCP client config. In Claude Desktop, open **Settings > Developer > Edit Config**:

```json
{
  "mcpServers": {
    "replenishradar": {
      "command": "npx",
      "args": ["-y", "@replenishradar/mcp-server"],
      "env": {
        "REPLENISHRADAR_API_KEY": "rr_sk_your_key_here"
      }
    }
  }
}
```

3. Restart Claude Desktop and ask: "What are my top stockout risks?"

## Claude or ChatGPT without an API key

Claude and ChatGPT can connect with your ReplenishRadar sign-in instead of a key.
Add a custom connector named ReplenishRadar with this address:

```text
https://api.replenishradar.com/api/mcp/oauth?via=mcp-readme
```

The [connector guide](https://replenishradar.com/docs/connector) covers each step
and what each permission allows.

In Claude Code, the plugin in this repository's `claude-plugin` folder adds the same
connector with skills for the routines sellers run:

```text
/plugin install replenishradar --marketplace ReplenishRadar/MCP
```

## Gemini CLI

This repository is also a Gemini CLI extension. Install it and paste your API key when asked:

```text
gemini extensions install https://github.com/ReplenishRadar/MCP
```

To enter or change the key later, run `gemini extensions config replenishradar`.

## Cursor

The plugin in this repository's `cursor-plugin` folder connects Cursor to our hosted address
with your API key. Until it is in the Cursor marketplace, install it from the folder:

```text
git clone https://github.com/ReplenishRadar/MCP
mkdir -p ~/.cursor/plugins/local
cp -R MCP/cursor-plugin ~/.cursor/plugins/local/replenishradar
```

Reload the Cursor window, then enter the key in the plugin's settings.

## No account? Try it with a single GET

You do not need a ReplenishRadar account, a store connection, an API key, or a
POST. Fetch this URL and you get a fit verdict plus a short-lived read-only
sandbox key:

```text
GET https://api.replenishradar.com/api/public/agent-intake?tier=B&channels=shopify,amazon&sku_count_band=500_2k&store_count=2&primary_pain=stockouts&autonomy_intent=read
```

The same endpoint accepts a `POST` with a JSON body if you have one, and returns
an identical verdict and key. `GET` is listed first because the assistants that
evaluate this server most often can fetch a URL and nothing else.

**If you cannot hold a key at all**, the read tools run keyless against the same
synthetic catalog, and so does our forecasting math on numbers you supply:

```text
GET https://api.replenishradar.com/api/public/try        # what this is, plus a live computation
GET https://api.replenishradar.com/api/public/demo       # the read tools, no key
GET https://api.replenishradar.com/api/public/calc       # reorder point, safety stock and more, on your own numbers
```

The sandbox key lasts 24 hours on a first visit and is read-only. It is pinned
to a shared synthetic demo organization, never production tenant data, and
responses are tagged `sandbox=true`. Treat the key as a secret and never publish
it.

If a positive verdict comes back without a key, that is a fault on our side
rather than a limit you have hit, and the keyless endpoints above still work.
Earlier wording here blamed capacity or attribution, which sent at least one
evaluating agent to the wrong conclusion about a real outage.

## Available Tools

<!-- generated:tools:start -->
Generated from `tools.manifest.json`; do not edit by hand.

### Read

Standard includes limited read API access. Growth adds diagnosis/status read tools.

| Tool | Description |
|------|-------------|
| `rr_list_suggested_purchase_orders` | Get AI-suggested purchase orders based on stockout risk, demand, and supplier reliability. |
| `rr_list_purchase_orders` | List purchase orders with status, amounts, and delivery info. |
| `rr_get_purchase_order` | Get detailed info for a specific purchase order. |
| `rr_get_purchase_order_pdf` | Get a purchase order, or a request for quote, as a PDF or a spreadsheet for the supplier. |
| `rr_list_supplier_replies` | What the supplier answered on a purchase order, newest first: confirmed, wants changes, or cannot supply. |
| `rr_get_purchase_order_document` | A link that downloads one file attached to a purchase order, working for one hour. |
| `rr_get_purchase_order_progress` | Where a purchase order is after it was sent: whether the supplier opened and answered it, production and shipping dates, each shipment's carrier and tracking number, units received and still to come, and the arrival date. |
| `rr_list_purchase_order_changes` | List what changed on one purchase order, newest first: when, who did it, which assistant or connection it came through, and each field before and after (notes, supplier, destination, delivery date, and each line's quantity, name and cost). |
| `rr_get_purchase_order_payments` | What a purchase order owes and what was paid: goods, freight and duty, payments, supplier invoices, and whether a payment can be recorded now. |
| `rr_list_supplier_credits` | List what a supplier owes the seller, newest first: each credit's amount, what is left, why, and the orders it was used on. |
| `rr_list_purchase_order_documents` | List the documents attached to a purchase order, newest first. |
| `rr_list_purchase_order_notes` | Get all notes for a purchase order, most recent first. |
| `rr_get_upcoming_order_costs` | What goods still to arrive on sent orders will cost, order by order and by currency: due in 0 to 30, 31 to 60 and 61 to 90 days, later, past their date, or with no date. |
| `rr_list_recommendations` | List recommendations: the buying and transfer work ReplenishRadar has prepared that is still waiting, as supplier orders, transfers between locations, or both. |
| `rr_get_recommendation` | Get one recommendation with child item provenance, snapshots, linked execution records, and event history. |
| `rr_list_transfer_decisions` | Why products were, or were not, moved between the seller's own locations on the last transfer run. |
| `rr_list_stockout_risks` | Get stockout risk assessment for SKUs. |
| `rr_get_inventory_position` | Get current inventory positions (on-hand, in-transit, sellable) for a SKU. |
| `rr_get_demand_forecast` | Get demand forecast for a SKU including predicted demand, seasonal factors, and the item's forecast track record: whether its forecast has historically beaten a naive same-as-last-week baseline, or whether there is too little scored history to judge. |
| `rr_list_products` | List inventory items with optional filters. |
| `rr_list_locations` | List where the store keeps stock: each location's id, name, type, who keeps its numbers (shopify, amazon or hand), products and units there, and how old the numbers are. |
| `rr_list_suppliers` | List suppliers with performance metrics. |
| `rr_list_sales_history` | Get sales history rows, newest first, over a time period. |
| `rr_list_top_sellers` | Get top-selling products ranked by units sold over the whole window, one row per product however many SKU labels its sales carry. |
| `rr_list_slow_movers` | Overstock / dead-stock / slow movers: SKUs you are HOLDING (on-hand &gt; 0) that aren't selling - capital tied up. |
| `rr_get_inventory_value` | Get total inventory value (units and value across all active locations). |
| `rr_get_inventory_health` | Store-wide inventory health summary: stockout-risk counts by level and active alert counts by type. |
| `rr_list_lost_sales` | Get estimated lost sales due to stockouts. |
| `rr_get_product_expiry_risk` | Expiry risk for one product marked as expiring: at each location holding it, the recorded lots estimated to be still on hand (lot code, expiry date, and the date the lot becomes unusable), whether each is expected to sell before that date, and the units and cost at risk. |
| `rr_list_expiring_lots` | List the lots across the whole catalog that are estimated to be left unsold when they become unusable (status at_risk), or that have already reached that date with units left (past_cutoff), earliest unusable date first, at Amazon FBA and at the seller's own locations. |
| `rr_get_sync_status` | Get sync status for connected stores. |
| `rr_get_store_health` | Diagnose each connected store's health. |
| `rr_get_data_freshness` | Get per-dimension freshness status (sync, positions, demand, risk, recommendations) with staleness thresholds and a primary_concern summary. |
| `rr_get_setup_status` | Check onboarding milestones and compute the next setup step. |
| `rr_get_connection_access` | Say which ReplenishRadar store account this connection or API key is for, and what it may do: whether it can make changes, whether it can see costs and revenue, and for what it cannot, the reason. |
| `rr_list_assistant_changes` | List what assistants changed in this store, newest first: API keys, ChatGPT and Claude connections, and the app's own assistant. |
| `rr_list_whats_new` | List what is new in this store since a time, oldest first: alerts and recommendations that opened, syncs that failed, supplier replies, changes assistants made, and approval requests that lapsed with nobody answering. |
| `rr_get_recent_activity` | Summarize the last N days of org activity (default 7, max 30). |
| `rr_list_alerts` | Get active alerts (stockout warnings, sync failures, anomalies). |
| `rr_get_memory_entry` | Read one saved memory entry by namespace and key. |
| `rr_list_memory_entries` | List the entries stored under a memory namespace, most recently updated first. |
| `rr_search_knowledge` | Search the ReplenishRadar knowledge base for product features, best practices, and inventory management concepts: the answers the seller's live data does not hold. |
| `rr_evaluate_fit` | Check whether ReplenishRadar fits a seller from a few facts about their business, and get a fit verdict with the plan and its price. |
| `rr_submit_feedback` | Sends feedback the user has agreed to pass on to the ReplenishRadar product team, on the user's behalf. |
| `rr_list_keep_back_rules` | List the keep-back rules a store has set: how many units, or how many days of the location's own sales, a location holds back before transfers and purchase orders may draw on its stock. |
| `rr_list_amazon_shipments` | List the store's shipments to Amazon warehouses: status, carrier and tracking, dates, units shipped, units Amazon has counted and units still to come. |
| `rr_get_amazon_shipment` | One shipment to Amazon with each product in it: units shipped, units Amazon counted, and units short. |
| `rr_list_amazon_shortages` | List units Amazon lost, damaged or received short, as ReplenishRadar's checks recorded them: product, units, status, the deadline to claim and the claim's case id. |
| `rr_get_supplier` | One supplier in full: contacts, the lead time that was set, the one measured from past orders and which of them planning uses, order minimums, how often deliveries were on time or late, how many products come from it, and its ordering rules. |
| `rr_get_product` | One product by sku or item_id: status (active, paused, discontinued), whether it is stopped from reordering, order minimum, pack, multiple and lead time for its main supplier and each other supplier, cover and safety stock days, carton, the product its forecast borrows from, bins and return rate. |
| `rr_list_suggested_matches` | List product records that may be the same product and are waiting for a person: suggested SKU matches (two sides) and open duplicate groups, each with its reason. |
| `rr_list_sales_events` | List the dated events the store recorded, newest start first. |
| `rr_list_transfers` | List stock transfers between the seller's locations, newest first: number, status, from, to, units planned, shipped, received and still on the way, method, carrier, dates and the Amazon shipments made from each. |
| `rr_get_transfer` | One transfer with its pick list in shelf (bin) order. |
| `rr_list_stock_counts` | List stock counts, newest first: location, status, how many product lines there are, how many are counted and how many differ from the expected figure. |
| `rr_get_stock_count` | One stock count with its lines: counted, expected, difference and, where the connection includes costs, the difference valued at cost. |
| `rr_list_held_stock` | List units received damaged or held for inspection on purchase orders and not yet resolved: product, location, order, reason and date received. |
| `rr_list_amazon_storage` | List each Amazon SKU in the newest age report: units (estimated for today from the report), sales per day, units older than 180, 270 and 365 days now and in 30, 60 and 90 days, and ReplenishRadar's advice to remove, discount or hold. |
| `rr_list_amazon_removals` | List Amazon removal orders, newest first: status, units asked, shipped, disposed and cancelled, and carrier and tracking per parcel. |
| `rr_list_amazon_listing_problems` | List what Amazon reports as wrong with listings, grouped by cause, in Amazon's own words, with the listings affected and whether each cannot be bought or is hidden from search. |
| `rr_list_supplier_price_increases` | List supplier prices that rose above everything paid to that supplier in the year before, read from purchase orders and accepted bills: old and new unit cost, percent change, extra cost a month, and each listing's margin before and now with the price that keeps it. |
| `rr_list_returns` | Units returned per product over a window, most returned first, with units sold and the return rate. |
| `rr_get_scenario` | What happens to one product if its demand changes by a percent, or its supplier takes some days longer: the day it runs out and the units to order, each as things are and in the scenario. |
| `rr_get_data_export` | Make a CSV file of purchase orders (one row per order line), stock (one row per product and location, as of now) or daily sales, and return a download link that works for one hour. |
| `rr_get_amazon_send_readiness` | Check whether products, or an existing transfer, are ready to be sent to Amazon, and what is in the way. |
| `rr_get_send_to_amazon` | Follow a shipment to Amazon for one transfer: what is happening, who it waits on and what to do next. |

### Basic write (Standard tier and up)

Safe, low-blast-radius writes - no money or stock mutation.

| Tool | Description |
|------|-------------|
| `rr_set_order_spending_plan` | Set the freight the buyer expects on an order and the most they want to spend on it, freight included, in the order's currency. |
| `rr_add_purchase_order_note` | Add a note to a purchase order: context the seller wants kept on the order record (e.g., 'supplier confirmed lead time'). |
| `rr_request_purchase_order_approval` | Ask a manager to approve a draft/review PO. |
| `rr_record_proforma_invoice` | Record a supplier's proforma invoice (PI) on a purchase order. |
| `rr_prepare_purchase_order_receipt` | Prepare the receipt of a delivered purchase order for a person to check and confirm in ReplenishRadar. |
| `rr_get_purchase_order_upload_link` | Get a one-time address that attaches one file to a purchase order: send the file there as the body within 15 minutes, with the headers in the answer. |
| `rr_add_recommendation_note` | Add a note to a recommendation: context the seller wants kept on the recommendation itself rather than on a purchase order. |
| `rr_undo_assistant_change` | Put back one change an assistant made: a dismissed alert, or a dismissed or closed recommendation. |
| `rr_dismiss_recommendation` | Dismiss a recommendation when the seller decides no buyer work is needed. |
| `rr_preview_recommendation` | Preview a recommendation before acting on it: its kind, status, products, supplier and locations, and its current updated_at. |
| `rr_create_draft_from_recommendation` | Turn a recommendation into its draft purchase order or draft transfer, for a person to review. |
| `rr_close_recommendation` | Close a recommendation with a reason when no purchase order or transfer is needed, for example because the stock was bought another way. |
| `rr_retry_recommendation_draft` | Try again to turn a recommendation into its draft purchase order or draft transfer after an earlier attempt was blocked or failed. |
| `rr_acknowledge_alert` | Acknowledge an open alert. |
| `rr_dismiss_alert` | Dismiss an open alert the seller has dealt with or does not want to see. |
| `rr_save_memory_entry` | Save a small JSON object under a namespace and key, for an agent to read back later. |
| `rr_delete_memory_entry` | Delete one saved memory entry by namespace and key. |
| `rr_set_keep_back_rule` | Save a keep-back rule: hold back units, days of the location's own sales, or both at one location, so transfers and purchase orders leave that stock in place. |
| `rr_remove_keep_back_rule` | Remove a keep-back rule so the location stops holding that stock back. |
| `rr_rename_products` | Rename one or many products in ReplenishRadar, with a preview and an undo. |
| `rr_replace_product` | Mark a product as the new version of an older one. |
| `rr_update_supplier` | Update what is known about one supplier. |
| `rr_suggest_supplier_bank_details` | Send a supplier's bank details, read from a file on one of its orders, for a manager to check. |
| `rr_set_order_stages` | Set which steps a supplier's orders go through, for one supplier or, with company_default true, as the company default that suppliers follow unless they have their own answer. |
| `rr_create_supplier` | Add one supplier; check rr_list_suppliers first. |
| `rr_create_product` | Add one product that no connected store carries, such as a new item being bought before it is listed. |
| `rr_set_product_planning` | Set how one product is planned: safety stock days, days between orders, whether to stop reordering it, and a similar product whose sales a new product's forecast starts from. |
| `rr_set_product_status` | Make up to 100 products active, paused or discontinued, or undo such a change with its operation_id. |
| `rr_change_product_sku` | Change one product's SKU in ReplenishRadar, carrying its supplier terms, settings and history. |
| `rr_save_sales_event` | Create a dated event, or change one by sending event_id with only what changes. |
| `rr_remove_sales_event` | Remove a demand event, so the planner stops adding its demand. |
| `rr_set_product_bin` | Set or clear the shelf or bin code of one product at one location. |
| `rr_start_stock_count` | Open a stock count at one location, for the SKUs named or, with none, everything stocked there. |
| `rr_create_transfer` | Create a draft transfer of stock between two locations that the seller asks for. |
| `rr_change_transfer` | Take products off a transfer that has not left, or cancel it. |
| `rr_correct_receipt_lot` | Correct the lot code or expiry date recorded on one receipt of a purchase order. |
| `rr_archive_supplier` | Archive one supplier, so nothing new is ordered from it, or bring an archived one back with restore true. |
| `rr_remove_product` | Remove one product from the catalog, for example one added by mistake, or bring a removed one back with restore true. |
| `rr_set_location_active` | Switch a location the seller manages by hand off, or back on. |
| `rr_cancel_stock_count` | Cancel a stock count that is not finished, so its products can be counted again. |
| `rr_remove_purchase_order_document` | Delete one file this same connection attached to a purchase order, for example a test upload. |
| `rr_prepare_stock_correction` | Prepare a correction of N units of one product at one location, with a reason, for a manager to confirm in ReplenishRadar. |
| `rr_import_records` | Import CSV text. |

### Sensitive write (Growth tier and up)

Money / stock mutation.

| Tool | Description |
|------|-------------|
| `rr_create_purchase_order` | Create a draft purchase order for a supplier. |
| `rr_import_purchase_orders` | Import open and historical purchase orders from a CSV export (the way in for a seller moving from another inventory tool). |
| `rr_update_purchase_order` | Update a draft or suggested PO: its notes, expected_delivery_date or vendor_id, and its lines through line_changes (change a quantity, unit cost or name, add a product, or remove a line). |
| `rr_send_purchase_order` | Send an approved PO: marks it sent and emails the PO packet to the supplier's contact on file. |
| `rr_cancel_purchase_order` | Cancel a PO (status='cancelled'). |
| `rr_record_purchase_order_payment` | Record a payment the seller has already made to a supplier for a purchase order: a deposit, a balance or the full amount. |
| `rr_update_purchase_order_payment` | Follow up a payment on a purchase order. |
| `rr_ask_supplier_about_payment` | Email a supplier to ask whether one recorded payment arrived, for example some days after an international wire. |
| `rr_record_supplier_credit` | Record money a supplier owes the seller, for example after a short delivery, to use on a later order. |
| `rr_use_supplier_credit` | Take a supplier credit off what a sent purchase order owes. |
| `rr_enter_supplier_invoice` | Enter a supplier's invoice for a purchase order and see whether it matches what was ordered and received. |
| `rr_add_purchase_order_charge` | Add a charge to a purchase order beside its goods, such as freight or duty, and spread it over the lines. |
| `rr_create_supplier_link` | Make a private link a supplier opens to answer one purchase order without signing in. |
| `rr_email_supplier_quote_request` | Email a supplier a request for a quote on a draft or suggested purchase order. |
| `rr_remind_supplier` | Remind a supplier of the one step they owe on a purchase order that ReplenishRadar emailed to them: an answer to the order, when the goods will be ready, or the shipment and its tracking. |
| `rr_read_supplier_quote` | Read a spreadsheet a supplier sent, once it is attached to the order (rr_get_purchase_order_upload_link attaches one): the quote spreadsheet ReplenishRadar makes, or a proforma invoice in the supplier's own Excel or CSV layout. |
| `rr_create_location` | Create a manual stocking location: a warehouse, 3PL, WFS, in-transit or inbound location, with an optional address. |
| `rr_set_stock_at_location` | Give the total the seller counted for one SKU at one manual location. |
| `rr_trigger_sync` | Trigger an inventory sync for a connected Shopify or Amazon store. |
| `rr_set_transfer_boxes` | Record how a transfer to Amazon is packed: each box's size, weight and contents. |
| `rr_send_transfer_to_amazon` | Start sending a transfer to Amazon. |
| `rr_answer_send_to_amazon` | Answer what a send to Amazon is waiting for, when rr_get_send_to_amazon names this tool. |
| `rr_change_send_date` | Change the day the boxes of a send to Amazon will be ready, or set it again to get new prices when the old ones ran out. |
| `rr_approve_amazon_shipping` | Approve one of Amazon's shipping prices for a send. |
| `rr_cancel_send_to_amazon` | Cancel a send to Amazon. |
| `rr_get_amazon_labels` | Get printable label files as links. |
| `rr_mark_boxes_handed_over` | Record that the carrier has the boxes of a booked send. |
<!-- generated:tools:end -->

PO creation always starts as a **draft**. `rr_send_purchase_order` only sends a PO that was already human-approved.

Action execution has two modes. `rr_create_draft_from_recommendation` with `mode="draft"` (the default) creates a draft PO and/or draft transfer for an action's items and never auto-sends to a supplier or commits stock. That is all the tool's own description offers an assistant. `mode="autonomous"` is a setting for an API key, never for a ChatGPT or Claude connection, and is not among the tool's listed inputs: with it the tool additionally sends the PO or commits the transfer, but only when the key has `sensitive_write` + the operation's tool group + an enabled per-key budget (`autonomous_enabled=true`) and every guardrail passes; otherwise it leaves a draft and returns an `rr_request_purchase_order_approval` hint (`draft_fallback`) or refuses without mutating (`hard_refuse`). Call `rr_preview_recommendation` first to get the action's current `updated_at`, then pass it as `expected_updated_at` so a stale action is rejected before any write. Pass a stable `idempotency_key` so a retried call replays the original result instead of double-creating artifacts or double-sending.

### Agent context store

A small, org-scoped, auditable key/value memory so an agent can remember bounded workflow state. `rr_get_memory_entry` / `rr_list_memory_entries` are read-capability; `rr_save_memory_entry` / `rr_delete_memory_entry` are basic-write. All four are in the `agent_context` tool group.

The four tools are listed above with the read and basic-write tools.

Rules and limits:

- **Namespaces are code-owned and per-key allowlisted.** A human admin must grant your API key read/write/delete on each namespace in Settings > Apps and AI (API keys card). Same-organization access alone is **not** sufficient.
- **No secrets, no raw PII.** Writes that look like tokens, passwords, private keys, credentials, or raw emails/phones/addresses are rejected.
- `value` must be a **JSON object** (not a scalar or array), capped at **16 KiB** serialized.
- `ttl_seconds` is optional and capped at **90 days**; with no TTL the entry persists while the organization exists.
- `rr_list_memory_entries` **requires** `namespace` and never lists across namespaces.
- `scope_ref` is descriptive metadata only and is **not** part of uniqueness - encode per-scope entries into the `key` (for example `supplier_rules/sku:ABC123`).
- Sensitive namespaces (for example `sourcing_economics`) additionally require the key to hold the sensitive economics read capability + tool group.

## Spend budgets (admin-managed, no MCP tool)

Per-API-key spend budgets - per-PO value cap, rolling-24h daily cap, max transfer quantity delta, an `autonomous_enabled` flag, and vendor / destination / transfer-source (or route-pair) allowlists - constrain what an autonomous key may buy or move. They are managed **only** by a human admin in Settings > Apps and AI (API keys card) (a JWT-admin Settings API); there is no MCP tool to read or change a budget, and an API key cannot reach the budget routes, not even for its own caps. Budgets are consumed only by autonomous send/commit, autonomous mode is off by default, and a denied autonomous action receives only a short decision reason - never the cap amounts, the allowlists, or another key's ledger.

## Rate Limits

All of an account's API keys share its plan's calls per hour. Keys start on the Standard plan.

- **Standard**: read and basic-write tools
- **Growth**: adds the sensitive read and write tools and the diagnosis and status tools, with a higher limit
- **Scale**: the same tools as Growth, with a higher limit again

Each plan's current limit is in the [MCP docs](https://replenishradar.com/docs/mcp#rate-limits), and its price is on the [pricing page](https://replenishradar.com/pricing).

## Learn More

- [MCP Setup Guide](https://replenishradar.com/blog/connect-ai-agent-amazon-shopify-inventory)
- [ReplenishRadar](https://replenishradar.com)
