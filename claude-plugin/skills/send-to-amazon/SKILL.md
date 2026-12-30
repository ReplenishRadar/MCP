---
name: send-to-amazon
description: Send stock from the seller's own warehouse to Amazon with ReplenishRadar, from checking what is in the way to the carrier taking the boxes. Use when the seller wants to restock Amazon or make an FBA inbound shipment, says how a transfer is packed, asks where a shipment to Amazon stands, wants box or product labels, says the carrier picked the boxes up, or wants to change or cancel such a transfer.
---

# Send to Amazon

Takes a transfer from nothing to the carrier. The person decides the products, the units, how it is packed, the day it is ready and the shipping cost. Never fill in one of these for them.

## Before anything exists

1. **Check first.** Call `rr_get_amazon_send_readiness` with the `items` and where they ship from. Creating the transfer can hold the stock at the origin, so this comes before it. `can_send` true means nothing is in the way. Null means part could not be read: say so, never that it is ready.
2. **Say what is in the way**, and who fixes it. A product with no Amazon listing, or two, is fixed by the person.
3. **Create the transfer** with `rr_create_transfer`, once the person has agreed to the products and units. Say whether it holds the stock.

## Packing

Ask for each box: its size, its weight, whether that weight was read off a scale, and what is in it. The product's own size is not the box's size. Record them with `rr_set_transfer_boxes`. It replaces the whole list, so send every box, and say how many are the same instead of repeating them. When boxes are already recorded, read them with `rr_get_send_to_amazon` and send the `layout_version` it shows.

A send does not start until every unit is in a box with a scale weight. Do not ask the person to agree to a guess.

## Sending

1. **Start** with `rr_send_transfer_to_amazon` when the person says to send and gives the day the boxes will be ready.
2. **Follow it** with `rr_get_send_to_amazon`. It says what is happening, who it waits on, and the `next_step`. When it waits on Amazon, tell the person to ask again later instead of calling in a loop.
3. **Answer what it waits for** with `rr_answer_send_to_amazon`, in the person's own words: which packing option, another look after they fixed something, or who hands the boxes over.
4. **The shipping cost.** Nothing is booked or charged until it is approved. Unless `next_step` names `rr_approve_amazon_shipping`, a person approves it on the transfer's page. When it does, the store lets this connection approve: show the total of each option, and approve one only when the person says yes to that total or told you beforehand to approve. It spends money.
5. **A new date**, or costs that expired: `rr_change_send_date`. It gets new shipping costs.

## Labels and pickup

Call `rr_get_amazon_labels` with `kind` `boxes` once Amazon has booked the shipment, and `kind` `products` for the barcode labels on the units. Each Amazon shipment has its own sheet, and each box needs the label from its own shipment's sheet.

Call `rr_mark_boxes_handed_over` only when the person says the carrier took the boxes, never because labels were printed. On a transfer that holds stock the units leave the origin then, and it cannot be undone here.

## When something changes

- Amazon refuses a product, or the person changes their mind about one: `rr_change_transfer` with `remove_products`. Cancel a send that is under way first.
- Stop the shipment and keep the transfer: `rr_cancel_send_to_amazon`. If Amazon had already booked it, Amazon decides whether the charge is returned.
- Call the whole thing off: cancel the send, then `rr_change_transfer` with `cancel`.

A refusal says what is true now. Read the send again before deciding, and never repeat a refused call unchanged.
