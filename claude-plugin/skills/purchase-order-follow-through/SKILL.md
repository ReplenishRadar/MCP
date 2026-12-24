---
name: purchase-order-follow-through
description: Review, update, approve and send purchase orders in ReplenishRadar. Use when the seller asks about open or late purchase orders, what is on a PO, whether a supplier got or answered an order, where an order is or when it arrives, what is still owed on it, which orders wait for approval, wants the order or a quote request as a file for the supplier, wants to add a note, change a draft, request approval, send an order to a supplier, record a proforma invoice, a payment, a supplier invoice or a freight or duty charge, cancel an order, or import orders from a spreadsheet.
---

# Purchase order follow-through

Purchase orders move draft, approved, sent, then confirmed or proforma-received, in transit, received. Reading is always allowed. Every change below needs the "make changes" permission on the connection, and Claude asks before each one.

## Reading orders

- List: `rr_list_purchase_orders`, filtered by `status` (for example `draft,sent`) or `vendor_id`, or `search` on part of a PO number.
- One order: `rr_get_purchase_order` with the PO number (for example `PO-1042`) or id. Lines come in pages; follow `cursor` until `has_more` is false before totalling anything. Name a line by its `full_name`, which includes the variant. A line with `same_name_skus` reads the same as those other products: tell the seller which SKU this one is, and offer to give the line a name of its own before the order goes out.
- Orders waiting on someone: `rr_list_purchase_orders` with `waiting_on` `your_answer_to_supplier` (the supplier replied and nobody has answered) or `approval` (`can_approve` names who may approve).
- Context: `rr_list_purchase_order_notes` and `rr_list_purchase_order_documents` for what has been said and attached.

`supplier_delivery_status` says whether the supplier received the order email: `emailed` means delivered, `queued` means waiting for the supplier's quiet hours, `unknown` means it could not be confirmed, `failed` means it did not go, null means never emailed.

## After an order is sent

- What the supplier said: `rr_list_supplier_replies`. Lead with `needs_your_answer`; accepting or rejecting a reply is done in ReplenishRadar. Name the `changed_lines`, and say how many lines were accepted as ordered. If `bank_details_proposed` or `payment_details_in_text` is true, tell the seller to confirm bank details with the supplier before paying. The order's Supplier Response tab in ReplenishRadar shows the message. It checks only details entered in the form's bank fields, not a number written in the message.
- Where it is: `rr_get_purchase_order_progress`. Give `arrival.date` and say whether it comes from a shipment or the order. If `supplier_proposed_date` is set, say the supplier has asked for that date and nobody has accepted it.
- What is owed: `rr_get_purchase_order_payments`. If `payment.blocked_reason` is `invoice_match_required`, the supplier's invoice has to be entered and matched first (`rr_enter_supplier_invoice`); a deposit can still be recorded. If `remaining_is_complete` is false, say which charges the balance leaves out.
- How a supplier is ordered from: `ordering_rules` on `rr_list_suppliers`. Changing those rules is done in ReplenishRadar.

## Getting a file for the supplier

`rr_get_purchase_order_pdf` returns a link that downloads a PDF for one hour. Nothing is sent to the supplier: give the seller the link.

- To ask for a price, use `document_type` `quote_request`. It is titled as a request for quote and never shows the seller's costs. Notes are left out, because a note can mention a price: read them before passing `include_notes` true.
- For an approved order, use `document_type` `purchase_order`. A draft is refused; offer approval or a quote request instead.
- Say what the file shows from `prices_included` and `notes_included`. If `lines_without_cost` is above zero, tell the seller those lines print at 0.00 before they pass the file on.

## Changing orders

Before any change, show the seller exactly what will change and get a yes.

| Seller wants to | Tool | Notes |
|---|---|---|
| Add a note | `rr_add_purchase_order_note` | Adds a record; the order itself is unchanged. |
| Change a draft's notes, delivery date or supplier | `rr_update_purchase_order` | Drafts and suggested orders only. Notes passed here replace the existing notes. |
| Change, add or remove a draft's lines | `rr_update_purchase_order` with `line_changes` | See below. |
| Get approval | `rr_request_purchase_order_approval` | A manager approves in ReplenishRadar within 15 minutes. No email is sent. |
| Send to the supplier | `rr_send_purchase_order` | See below. |
| Record the supplier's proforma invoice | `rr_record_proforma_invoice` | Only with details the seller gives you. Send only the fields you have. |
| Record a payment, enter the supplier's invoice, add freight or duty | `rr_record_purchase_order_payment`, `rr_enter_supplier_invoice`, `rr_add_purchase_order_charge` | See Money on an order. |
| Cancel | `rr_cancel_purchase_order` | Cannot be undone here. Received orders cannot be cancelled. |
| Import orders from a spreadsheet | `rr_import_purchase_orders` | Run with `preview` true first and show the result; import with `preview` false only after the seller agrees. |

## Changing a draft's lines

1. Read the order with `rr_get_purchase_order`, every page. Keep each line's `id` and the order's `revision`.
2. Show the seller each line that will change, before and after, by `full_name` and SKU, and get a yes.
3. Call `rr_update_purchase_order` with `expected_revision` and one entry in `line_changes` per line: `set` (quantity, `unit_cost` or `name`), `add` (sku and quantity) or `remove`. Lines you do not name stay as they are.
4. If it says the order changed since it was read, nothing was saved. Read it again and check the change still makes sense before sending it.

If the order was set to send itself, a change stops that: tell the seller it now waits for them. A new order is not needed to correct a draft; two live drafts for the same goods is how the wrong one gets sent.

## Money on an order

These need a connection that includes costs. Read `rr_get_purchase_order_payments` first: it says what is owed, what was paid and what holds a payment back.

- **A payment** records money the seller has already sent. It moves none. The supplier is emailed only with `notify_supplier` true, so ask first. A balance or full payment can wait for a matched invoice; a deposit never does.
- **An invoice** is entered with the quantities and unit costs printed on it, never copied from the order: copying hides the mismatch the check is for. Read `differences` to the seller. A manager approves a mismatch in ReplenishRadar.
- **A charge** (freight, duty, insurance and so on) raises what the order owes and each unit's landed cost. It is added once the order has left draft, and removed only in ReplenishRadar.
- **"Nothing was recorded: a payment of the same amount is already on this order."** Ask the seller whether this is another one. Only if they say yes, call again with the ids it names added to `not_a_repeat_of`.

## Sending to a supplier

Sending emails a person outside ReplenishRadar and cannot be recalled.

1. Read the order with `rr_get_purchase_order`. It must be approved. If it is a draft, offer `rr_request_purchase_order_approval` instead.
2. Show the seller the supplier, the lines and quantities, and ask them to confirm sending.
3. Call `rr_send_purchase_order` with the `po_id`. Report `supplier_delivery_status`.
4. To email an already-sent order again, pass `resend` true. If the status was `emailed`, `partial` or `unknown`, the supplier may already have it: ask the seller before also passing `confirm_possible_duplicate` true.

## When something is refused

Explain the refusal in the seller's words: for example "this order is already approved, so only notes can be added". If the connection cannot make changes, the seller can reconnect ReplenishRadar and tick "make changes". Do not retry a refused change unchanged.
