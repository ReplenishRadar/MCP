---
name: recommendation-follow-through
description: Work through the buying and transfer recommendations ReplenishRadar has prepared. Use when the seller asks what recommendations are waiting, what ReplenishRadar wants them to order or transfer, to see why something was recommended, to turn a recommendation into a draft order or transfer, to retry one that failed, to add a note to one, or to dismiss or close one they handled another way.
---

# Recommendation follow-through

ReplenishRadar prepares buying and transfer work for the seller: a supplier order, a transfer between locations, or both. Each piece is a recommendation that stays open until the seller acts on it. This skill reads that queue and carries out what the seller decides. Reading changes nothing. Every change waits for the seller's yes.

## Bringing one back

When the seller wants back a recommendation an assistant dismissed or closed, call `rr_list_assistant_changes`, find the row whose `can_undo` is true, and call `rr_undo_assistant_change` with its `id` as `change_id`. It is refused, with the reason, when nothing can be ordered or moved from it any more.

## Reading the queue

1. Call `rr_list_recommendations`. Page with `cursor` while `has_more` is true. Narrow it when the seller asks about one thing: `kind` set to `supplier_po`, `transfer` or `combined`, or `sku` for one product.
2. For the detail behind one, call `rr_get_recommendation` with its `action_id`. It returns the products and how many of each, anything already created from it, and its newest history. When the seller asks why, or how a quantity was worked out, call it again with `detail` `full`: without it the reasoning behind each line is left out, so never explain a quantity from the short answer. The products come in pages. When `events_truncated` is true, older history was left out; say the rest is on the recommendation's page in ReplenishRadar.

In the answer, group by kind. For each recommendation give what it is (order from which supplier, or transfer from where to where), how many products, and its status. Lead with the count: "5 recommendations are waiting: 3 supplier orders and 2 transfers."

## Acting on one

Only when the seller asks, one recommendation at a time:

1. **Preview first.** Call `rr_preview_recommendation` with the `action_id`. It changes nothing, but it is the first step of acting, so it needs the "make changes" permission. Show the seller what would be created. Keep the `updated_at` it returns.
2. **Wait for a yes.** Then call `rr_create_draft_from_recommendation` with the `action_id`, the preview's `updated_at` as `expected_updated_at`, and a fresh value of your choosing as `idempotency_key`. This creates a draft purchase order or transfer. Nothing is sent to a supplier.
3. **If the call is refused because the recommendation changed**, read it again with `rr_preview_recommendation`, show the seller what is different, and ask again. Do not resend the old `expected_updated_at`.
4. **If an earlier attempt failed**, use `rr_retry_recommendation_draft` with the same three inputs, read fresh. It does the same work as the create-draft tool.

Tell the seller that a new purchase order also notifies their connected Shopify store, where their own automations can act on it.

To move stock that was not suggested, use `rr_create_transfer`. It makes a draft: no stock moves until a person ships it in ReplenishRadar.

After a transfer has been created, `rr_list_transfers` shows how far along it is and `rr_get_transfer` gives its pick list. When `labels_needed` is null, tell the seller to check prep in ReplenishRadar: it means unknown, not none.

Sending the draft to a supplier is a separate step. See the purchase-order-follow-through skill.

## When the seller will not act on it

- **Not needed.** Call `rr_dismiss_recommendation` with the `action_id` and, if the seller gave one, a `reason`.
- **Handled another way** (ordered by phone, moved the stock themselves). Call `rr_close_recommendation` with the `action_id`, a `reason`, an `idempotency_key` and the `expected_updated_at` from a fresh read. No purchase order or transfer is created.
- **Just a note.** Call `rr_add_recommendation_note` with the `action_id` and the `note`. It adds a record and changes nothing else.

Both dismiss and close take the recommendation off the open lists, so confirm which one the seller means before calling either.

## Rules that keep the answer honest

- The preview leaves out cost and revenue figures. Do not estimate an order's value from it.
- A preview fails for a recommendation that is already finished. Say it is already done and show what was created from it with `rr_get_recommendation`.
- If a write is refused because the connection cannot make changes, tell the seller they can reconnect ReplenishRadar and tick "make changes" on the sign-in screen. Do not retry the write.
