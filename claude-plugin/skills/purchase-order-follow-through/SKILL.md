---
name: purchase-order-follow-through
description: Review, update, approve and send purchase orders in ReplenishRadar. Use when the seller asks about open or late purchase orders, what is on a PO, whether a supplier got or answered an order, where an order is or when it arrives, what is still owed on it, which orders wait for approval, wants the order or a quote request as a file for the supplier, wants to add a note, change a draft, request approval, send an order to a supplier, email a supplier for a quote, remind or chase a supplier about a sent order, record a proforma invoice, a payment, a supplier invoice, a freight or duty charge or a credit the supplier owes, cancel an order, or import orders from a spreadsheet.
---

# Purchase order follow-through

Purchase orders move draft, approved, sent, then confirmed or proforma-received, in transit, received. Reading is always allowed. Every change below needs the "make changes" permission on the connection, and Claude asks before each one.

## Reading orders

- List: `rr_list_purchase_orders`, filtered by `status` (for example `draft,sent`) or `vendor_id`, or `search` on part of a PO number.
- One order: `rr_get_purchase_order` with the PO number (for example `PO-1042`) or id. Lines come in pages; follow `cursor` until `has_more` is false before totalling anything. Name a line by its `full_name`, which includes the variant. A line with `same_name_skus` reads the same as those other products: tell the seller which SKU this one is, and offer to give the line a name of its own before the order goes out.
- Who changed an order, and what it said before: `rr_list_purchase_order_changes`. `assistant` null means none was recorded, not that no assistant was used. If `earlier_version_kept` is false, say that what changed then is not known.
- Orders waiting on someone: `rr_list_purchase_orders` with `waiting_on` `supplier` (the supplier owes the next step), `you` (the seller does), `late` (past a date, whoever it waits on), `your_answer_to_supplier` (the supplier replied and nobody has answered) or `approval` (`can_approve` names who may approve). `supplier`, `you` and `late` cover orders not yet fully received. Each order's `turn` says who it waits on and why. Say how long only when the turn gives a start date, and say an order is late only when `delivery_overdue` or the turn's `overdue` is true; where a date is missing, say no date is set. If `could_not_read` is above zero, say that many orders could not be checked.
- Context: `rr_list_purchase_order_notes` and `rr_list_purchase_order_documents` for what has been said and attached.

`supplier_delivery_status` says whether the supplier received the order email: `emailed` means delivered, `queued` means waiting for the supplier's quiet hours, `unknown` means it could not be confirmed, `failed` means it did not go, null means never emailed.

## Getting prices from a supplier

An order the supplier does not have yet can go out for a quote by email, or as a page or a file the seller passes on.

To email it, on a draft or suggested order, use `rr_email_supplier_quote_request`. It emails a person outside ReplenishRadar and cannot be recalled. The supplier is shown the order's products as the seller last saw them, so it works only after the seller has asked for prices on that order in ReplenishRadar themselves. If the answer says nobody has, ask the seller to open the order there and choose Ask for prices once, then try again.

1. Call it with `preview` true. If `allowed` is false, the `refusal` says why and its `next_step` says what to do: every refusal has one. Give the seller both in their words, and do not try to get round it. Never write or change a supplier's address to make it go.
2. Show the seller the supplier, the address when the answer has one, the subject, what the supplier will see and whose inbox gets the reply, and get a yes.
3. Call it without `preview`. Report what the answer says happened: when it says the email may have gone, say so and do not ask again yet. Say whose inbox the answer names for replies.
4. If it says a request already went, ask the seller to check that inbox, and only then pass `ask_again` true.

To pass it on instead, neither of these emails anyone:

- **A page the supplier fills in**: the supplier page tool makes one. The supplier opens it and types prices there. On a draft it asks for a quote and never shows the seller's costs, and it is refused until the seller has asked for prices on that order in ReplenishRadar themselves. Say that anyone who gets the page can open it without signing in, including anyone it is forwarded to.
- **A spreadsheet**: `rr_get_purchase_order_pdf` with `document_type` `quote_request` and `format` `xlsx`. On a draft it shows the products as the seller last asked that supplier for prices, and it is refused until the seller has asked for prices on that order in ReplenishRadar themselves.

When the spreadsheet comes back filled in, ask the seller to add it on the order's Supplier tab in ReplenishRadar, which reads it there. If it is already among the order's files:

1. Find its id with `rr_list_purchase_order_documents`, then call `rr_read_supplier_quote` without `save`.
2. Read the seller the prices and every row under `problems`. Never fill in a price for a row it could not read. `unpriced` names the lines left blank.
3. Only when they agree, call it again with `save` true. The order has not changed yet: they accept the reply in ReplenishRadar, on the order's Supplier tab.

## After an order is sent

- What the supplier said: `rr_list_supplier_replies`. Lead with `needs_your_answer`; accepting or rejecting a reply is done in ReplenishRadar. Name the `changed_lines`, and say how many lines were accepted as ordered. If `bank_details_proposed` or `payment_details_in_text` is true, tell the seller to confirm bank details with the supplier before paying. The order's Supplier tab in ReplenishRadar shows the message. It checks only details entered in the form's bank fields, not a number written in the message.
- Where it is: `rr_get_purchase_order_progress`. Give the `date` in `arrival` and say whether it comes from a shipment or the order. If `supplier_proposed_date` is set, say the supplier has asked for that date and nobody has accepted it.
- What is owed: `rr_get_purchase_order_payments`. If `payments_tracked` is false, say that ReplenishRadar does not track payments for that order, so it cannot say whether it has been paid or what is still owed; any payments listed are only the ones someone recorded. If the `blocked_reason` in `payment` is `invoice_match_required`, the supplier's invoice has to be entered and matched first (`rr_enter_supplier_invoice`); a deposit can still be recorded. If `remaining_is_complete` is false, say which charges the balance leaves out.
- How a supplier is ordered from: `ordering_rules` on `rr_list_suppliers`. Changing those rules is done in ReplenishRadar.
- One supplier in full: `rr_get_supplier`. Say which lead time planning uses (`planning_uses` in `lead_time`). With `on_time_percent` null, say how many deliveries were counted and not that the supplier is late or on time.
- A cost that is a guess: send `cost_is_estimate` true with it in `line_changes`, and false with the supplier's price once it comes. `spending` on the order says how much of the total is still an estimate; say that beside the total.
- Expected freight or a budget: `rr_set_order_spending_plan`. Report `left_to_spend`, or how far over the limit the order is, and that the limit does not stop the order from being sent. It is never on anything the supplier gets.
- Correcting a lead time or an order minimum: `rr_update_supplier` with `preview` true, show before and after, then send it again without `preview`. Pass on `timing_notes`.
- A supplier's contact name, phone, address, terms, timezone or legal name learned while working an order: send it on `rr_update_supplier`. It is saved as a suggestion, not on the supplier's card, so say that a manager has to use it on the supplier's Details tab in ReplenishRadar and give the `review_url`. Never say the card was updated. Leave bank details out of it; they go through `rr_suggest_supplier_bank_details`.
- A supplier's bank details on a proforma or an invoice: `rr_suggest_supplier_bank_details` with the file's id and the values exactly as the file states them. Only a file a person on the seller's team attached is taken, so on a refusal ask the seller to attach it on the order's Documents tab. They wait for a manager: say so, give the `review_url`, and never say the account was saved or is safe to pay.
- Something worth remembering about a supplier (a holiday shutdown, how they like to be paid, who to ask for): `note` on `rr_update_supplier`. It is added to the supplier's dated notes under the assistant's name and replaces nothing.
- What is still waiting on a supplier: `suggested_details` on `rr_get_supplier`.
- Which steps a supplier's orders go through: `order_stages` on `rr_get_supplier`. For each question say the answer in force and whether it is the supplier's own, the company's or the built-in one.
- Changing those steps: `rr_set_order_stages`. Call it without `save` first, show each answer before and after and how many open orders follow, then call it again with `save` true once the seller agrees. Send `company_default` true only when the seller means every supplier without an answer of its own, and say how many suppliers follow it. When `only_a_person_can_reverse` is true, say before saving that asking for a quote first can only be switched off again by a person. If it is refused, give the reason and say the change is made in ReplenishRadar, on the supplier's Purchasing tab or in Settings: an assistant cannot stop a quote being asked for first, cannot change a supplier whose orders send themselves, and cannot change the steps on an order a supplier already holds (`in_the_way` names those orders).
- What orders on the way will cost: `rr_get_upcoming_order_costs`. Call it the cost of goods still to arrive, never what is owed. When `alerts` has a cash alert, explain it with that alert's own numbers and do not add them to the totals.

## Reminding a supplier

When the supplier owes a step on an order that ReplenishRadar emailed them, use `rr_remind_supplier`. It emails a person outside ReplenishRadar and cannot be recalled. ReplenishRadar chooses the step (an answer, when the goods will be ready, or the shipment) and the words, and it never asks about a payment. It works only for an order a person approved in ReplenishRadar. If the answer says no person's review is on record, tell the seller to contact the supplier themselves.

1. Call it with `preview` true. If it says a send would not work, give the seller the reason and the next step, and when one could go if the answer says. Do not try to get round it, and never write or change a supplier's address to make it go.
2. Show the seller the step and the sentence the supplier will read, the supplier, the address when the answer has one, the subject and whose inbox gets the reply, and get a yes. Pass on any note in the answer.
3. Call it without `preview`. Report what the answer says happened: when it says the email may have gone, say so and do not remind again yet.
4. If it says a reminder for this step already went, ask the seller to check the inbox it names, and only then pass `remind_again` true.

## Getting a file for the supplier

`rr_get_purchase_order_pdf` returns the order as a PDF, or as a spreadsheet with `format` `xlsx`, for the seller to open within one hour. Nothing is sent to the supplier: pass the seller what the answer gives them to open.

- To ask for a price, use `document_type` `quote_request`. It is titled as a request for quote and never shows the seller's costs. Notes and payment terms are always left out.
- For an approved order, use `document_type` `purchase_order`. A draft is refused; offer approval or a quote request instead. So is an order no person approved in ReplenishRadar: the seller gets that file from the order's page there.
- Say what the file shows from `prices_included` and `notes_included`. If `lines_without_cost` is above zero, tell the seller those lines print at 0.00 before they pass the file on.

## Files attached to an order

- Open one: `rr_list_purchase_order_documents` for the ids, then `rr_get_purchase_order_document`. What it returns opens the file and works for an hour. If `added_by` is supplier and the file shows bank details, tell the seller to confirm them with the supplier before paying.
- Attach one, such as label files: the seller adds it in ReplenishRadar, on the order's Files tab. Say which file and which order. The file is not emailed to the supplier.
- Delete one this connection attached, such as a test file: `rr_remove_purchase_order_document` without `save` says whether it can. Get a yes, then call it with `save` true. It cannot be brought back. When `allowed` is false, pass on why: the seller deletes that file on the order's Files tab in ReplenishRadar.
- `checked` is given only for a file the supplier sent. It says whether a person looked at it.

## A spreadsheet of orders, stock or sales

When the seller wants the data itself, for an accountant or a warehouse, call `rr_get_data_export`. What it returns works for an hour and anyone who has it can open the file. If `rows_written` is below `rows_found`, say the file was cut. For orders or sales, offer a shorter range. Stock takes no dates: say the file holds the first rows and the full list is in ReplenishRadar.

## Changing orders

Before any change, show the seller exactly what will change and get a yes.

| Seller wants to | Tool | Notes |
|---|---|---|
| Add a note | `rr_add_purchase_order_note` | Adds a record; the order itself is unchanged. |
| Change a draft's notes, delivery date or supplier | `rr_update_purchase_order` | Drafts and suggested orders only. Notes passed here replace the existing notes. |
| Change, add or remove a draft's lines | `rr_update_purchase_order` with `line_changes` | See below. |
| Get approval | `rr_request_purchase_order_approval` | A manager approves in ReplenishRadar within 15 minutes. No email is sent. See Approval requests. |
| Take back an approval request made by mistake | `rr_request_purchase_order_approval` with `withdraw` true | The order is unchanged. See Approval requests. |
| Send to the supplier | `rr_send_purchase_order` | See below. |
| Record the supplier's proforma invoice | `rr_record_proforma_invoice` | Before the order is sent it only compares: send the invoice's lines, charges and deductions, or its attached Excel or CSV file. Read the seller every difference. On a sent order it saves the details. |
| Mark a scheduled payment paid or cancel it, add a missing bank reference or receipt | `rr_update_purchase_order_payment` | See Money on an order. |
| Ask the supplier whether a payment arrived | `rr_ask_supplier_about_payment` | Emails the supplier, so ask first. Once a day for one payment. |
| Record a payment, enter the supplier's invoice, add freight or duty | `rr_record_purchase_order_payment`, `rr_enter_supplier_invoice`, `rr_add_purchase_order_charge` | See Money on an order. |
| Record money a supplier owes, or use it on an order | `rr_record_supplier_credit`, `rr_use_supplier_credit` | `rr_list_supplier_credits` shows what is owed. See Money on an order. |
| Receive a delivery | `rr_prepare_purchase_order_receipt` | Prepares the receipt; the seller confirms it in ReplenishRadar. See Receiving a delivery. |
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

- **A payment** records money the seller has already sent. It moves none. Give the bank's own number as `reference`: the supplier can read it. The supplier is emailed only with `notify_supplier` true, so ask first.
- **A full or balance payment that is held** waits for a matched invoice, or for every difference on the supplier's proforma to be accepted. `next_step` in `payment` says which. Never record it as a deposit to get past that: the order would then say a deposit was paid.
- **A payment that has not left the bank** is recorded with `status` `scheduled` and `paid_on` as the day it goes out. The order does not count it as paid. Once the seller says it left, use `rr_update_purchase_order_payment` with `action` `mark_paid`. Cancelling it here stops nothing at the bank, so say that.
- **Did it arrive?** For a wire abroad, ask some days after it left with `rr_ask_supplier_about_payment`, not when recording it.
- **A receipt** is attached to the order as document type `receipt`, then to the payment. The supplier does not see it until a person shows it: give the seller the `receipt_review_url`.
- **Money the supplier owes** shows as `supplier_credit`. When the `available` amount in `supplier_credit` is above zero, tell the seller before they pay the whole amount, and offer `rr_use_supplier_credit` once the order is sent. When the `overpaid_by` amount in `supplier_credit` is above zero, offer to record it with `rr_record_supplier_credit`, `about_po_id` and `from_overpayment` true. A credit for anything else, such as a short delivery, is recorded with the seller's own amount and reason. Neither tool tells the supplier: the seller asks them to deduct it.
- **An invoice** is entered with the quantities and unit costs printed on it, never copied from the order: copying hides the mismatch the check is for. Read `differences` to the seller. A manager approves a mismatch in ReplenishRadar.
- **A charge** (freight, duty, insurance and so on) raises what the order owes and each unit's landed cost. It is added once the order has left draft, and removed only in ReplenishRadar.
- **"Nothing was recorded: a payment of the same amount is already on this order."** Ask the seller whether this is another one. Only if they say yes, call again with the ids it names added to `not_a_repeat_of`.

## Receiving a delivery

Claude never adds the stock. It prepares the receipt, and a person confirms it.

1. Read the order with `rr_get_purchase_order`, every page, for the line ids and what is still open.
2. Ask what arrived, line by line, and whether any units are damaged. Never fill in the ordered quantity for a line the seller did not count.
3. Call `rr_prepare_purchase_order_receipt` with those lines. Say how many open lines were left out (`open_lines_left_out`): they start at zero.
4. Give the seller the `review_url`, and say that no stock has changed yet.

One line holds one condition. When some units of a line are damaged, prepare the good ones, and the damaged ones once those are confirmed. `prepared_receipt` on `rr_get_purchase_order_progress` says whether the receipt is still waiting, confirmed, discarded or out of date.

If it says the same delivery was already prepared, ask the seller whether this is another delivery. Only if they say yes, call again with the ids it names in `not_a_repeat_of`.

## Approval requests

A request stays open for 15 minutes. Ask once, then wait: asking again replaces the request and helps nobody.

- **Where it stands.** `rr_get_purchase_order_progress` returns `approval_request`. Its `state` is `open` (with `lapses_at`, and `can_approve` naming the people who may approve), `lapsed` (with `lapsed_at`) or `withdrawn`. It is null when the order was never asked about. The order's turn reads `approval` for an open request and for a lapsed one, so read `state` to tell them apart.
- **While it is open.** Tell the seller who can approve and when it lapses. If `rr_send_purchase_order` is refused because the order is not approved, its message says whether a request is already open. If one is, wait. Do not ask for approval again.
- **When it lapses.** Nobody approved it in time and the order is still a draft. `rr_list_purchase_order_changes` lists it as `approval_request_lapsed` at the time it lapsed, and `rr_list_whats_new` gives it as an event. Ask the seller whether to ask again.
- **Asked by mistake.** Call `rr_request_purchase_order_approval` with `withdraw` true. It takes back the request this connection made, lapsed or not, and leaves the order exactly as it was. It is refused for a request someone else made and for an order already approved. Never cancel an order to get rid of a request.

## Sending to a supplier

Sending emails a person outside ReplenishRadar and cannot be recalled.

1. Read the order with `rr_get_purchase_order`. It must be approved. If it is a draft, offer `rr_request_purchase_order_approval` instead, unless a request is already open (see Approval requests).
2. Show the seller the supplier, the lines and quantities, and ask them to confirm sending.
3. The email says a standard sentence and takes no words from you. If the seller wants to say something to the supplier, they send the order from its page in ReplenishRadar and type the message there.
4. Call `rr_send_purchase_order` with the `po_id`. Report `supplier_delivery_status`. If it is refused because no person's review of the order is on record (an automation approved it, or it was approved before late December 2026), the seller sends it from its page in ReplenishRadar.
5. To email an already-sent order again, pass `resend` true. If the status was `emailed`, `partial` or `unknown`, the supplier may already have it: ask the seller before also passing `confirm_possible_duplicate` true. A resend repeats the words a person typed for the last email, if there were any.

## When something is refused

Explain the refusal in the seller's words: for example "this order is already approved, so only notes can be added". If the connection cannot make changes, the seller can reconnect ReplenishRadar and tick "make changes". Do not retry a refused change unchanged.
