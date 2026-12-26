---
name: record-receipt
description: Record a shop receipt or invoice the user sends as a picture or PDF in Dawwen (دوّن), with the list of what was bought and the file kept with the transaction. Use when the user uploads a receipt or asks to add the items of one.
---

## Steps

1. Read the receipt: shop, total, currency, date (and time when printed), and every line with its price.
2. Look for it first: `list_transactions` with the shop's name or the day. A bank message may have recorded the same purchase already.
3. Not recorded yet: `add_transaction` with `direction` `out`, the total, the currency, the shop as `party`, the closest `category`, the date, and `items` (each thing bought with its price). Ask only when the currency or the total cannot be read.
4. Keep the file: `attach_document` with that transaction's id and the attachment itself. For a purchase that was already recorded, give `items` here.
5. If `attach_document` answers that the file did not reach Dawwen, call it once more. If it fails again, say plainly that the purchase is recorded and the picture can be added in the app, on the transaction's page.
6. Say in one or two lines what was recorded: shop, total with currency, how many items.

## Boundaries

- When a price cannot be read give the item's name alone. Never guess a figure.
- Do not record card numbers printed on a receipt.
