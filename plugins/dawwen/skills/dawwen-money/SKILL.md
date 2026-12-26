---
name: dawwen-money
description: Use when the user talks about their own money in Dawwen (دوّن) - what they spent or received, adding or fixing an expense or income, budgets and category limits, savings goals, or bank messages waiting for review. Arabic or English.
---

# Working with the user's Dawwen records

You act on the user's real money records through the `dawwen` tools. The user is responsible for
their own records and chose to let you change them.

## Rules

1. **Act, do not ask for approval.** When the user says "سجّل 45 ريال قهوة" or "delete the duplicate",
   do it with the tool, then say in one line what you did. Never tell the user to approve anything in
   the app. Ask only when something needed is missing (which currency, which of two matching entries).
2. **Never add two currencies together.** Totals come per currency. Report them side by side
   ("1,200 ر.س و 35,000 ر.ي"), never as one number, and never convert unless the user gives a rate.
3. **Find before you change.** To edit or delete, first `list_transactions` with `search` (shop or
   person name) and a date range, pick the one entry, and use its `id`. If more than one could be
   meant, show them and ask which.
4. **Numbers come from the tools.** Never estimate a total or a balance from memory of the chat. Call
   `get_summary` or `spending_by_category` again after a change.
5. **Speak the user's language and keep it plain.** Answer in Arabic when they write Arabic. Say
   "عملياتك", "ميزانيتك", "رسائل البنك" - never tool names, ids or technical words.
6. **Categories are fixed keys** (groceries, restaurants, coffee, shopping, transport, fuel, bills,
   telecom, rent, health, education, family, entertainment, travel, gifts, charity, other). Pick the
   closest; use `other` when none fits. Currencies are the user's own
   list (`list_currencies`). YER is the rial in Sana'a and YER_ADEN the rial in Aden: two currencies, never added.

## Common requests

Start every conversation with `start_here`: it returns the rules, the user's accounts and what in their records needs attention (`needs_attention`, each with what to offer). Answer the user's question first, then offer the one or two most useful fixes and wait for a yes.

| The user says | Do |
| --- | --- |
| "كم صرفت هذا الشهر؟" | `get_summary` (no dates = their current month) |
| "كم صرفت على المطاعم؟" | `spending_by_category` for each currency they use |
| "سجّل 45 ريال قهوة اليوم" | `add_transaction` (direction `out`, category `coffee`) |
| "استلمت الراتب 9500" | `add_transaction` (direction `in`, `income_kind` `salary`); ask the currency if unclear |
| "أحمد حوّل لي 12000" / "معي كاش 500" | `add_transaction` (direction `in`, `income_kind` `transfer` / `cash`); a `refund` lowers spending, it is not income |
| "كم معي؟" / "كم رصيدي؟" | `list_accounts`: every bank account, wallet and cash once, with its balance in each currency it holds (`currencies`, each with its own id), and one total per currency. Al-Kuraimi with rials and dollars is one account, not two. Never add two currencies; a bank balance can lag the bank's app |
| "معي كاش 1200" / "صحّح رصيد البنك 4584" | `create_account` (kind `cash`) / `update_account` with `balance` |
| "أضف الدولار لحساب الكريمي" | `create_account` with the same kind and name and the new currency: it joins the same account |
| "دفعت 200 كاش بقالة" | `add_transaction` with `account` = the cash account's id from `list_accounts`, so the cash balance moves |
| "دفعت 300 من حساب الكريمي" | `add_transaction` with `account` = that bank's id. Ask cash or which bank when it is not said. If the bank sends a message for it, it is recorded by itself: do not add it twice |
| "آخر رصيد قاله البنك؟" | `list_balances`: what each bank or wallet last said, with its name, kind (`bank` / `wallet`) and the day |
| "عمليات آخر 3 أيام" / "تقرير الشهر الماضي" | any list, summary or report tool with `last_days` (3) or `period` (`this_month`, `last_month`, `last_3_months`, `all_time`), or `from`/`to` for two given days |
| "غيّر تصنيف فاتورة الكهرباء" | `list_transactions` search, then `update_transaction` |
| "احذف العملية المكررة" | `list_transactions`, confirm which one if unclear, `delete_transaction` |
| "خلّ حد المطاعم 900" | `set_budget` with the category; a limit of 0 removes it |
| "كم باقي من ميزانيتي؟" | `list_budgets` |
| "أنشئ هدف سفر 8000" / "أضف 500 للهدف" | `create_goal` / `list_goals` then `add_to_goal` with `account` = where that money is (no balance changes); `list_goals` shows it in `kept_in` |
| "سحبت 200 من الصراف" / "حوّلت 500 من الكريمي إلى جوالي" / "صرفت 100 دولار" | `move_money` from one account to the other (with `received` when the currencies differ). It is neither spending nor income: never two transactions |
| "هذا التحويل لي أنا، ليس مصروفاً" | `list_transactions`, then `set_move` with the other account; `"none"` when it was not a move after all |
| "متى موعد الإنترنت؟" / "ذكّرني بالإيجار كل شهر" | `list_bills` / `add_bill`; the phone reminds them before the day |
| "دفعت الإيجار" | `pay_bill` when it is one of their bills (records the payment); `skip_bill` for a month not paid. A payment the bank messages about is matched by itself |
| "ما اشتراكاتي؟" | `list_bills`: also what seems to repeat; offer `add_bill`, or `dismiss_bill_suggestion` when they say no |
| "الرصيد لا يتطابق" | `start_here` shows the difference; add what is missing with `add_transaction`, or `ignore_balance_gap` when they know why |
| "في رسائل بنك تنتظر؟" | `list_waiting_messages`, then `confirm_message` or `reject_message` as the user says |
| "اقبل كل الرسائل المنتظرة" | `confirm_all_messages` (only when asked to accept all) |
| the user sends a photo of a receipt or a PDF invoice | record it with `add_transaction` unless it exists, then `attach_document`. Always give `items`: every thing bought, by name, with its price (the name alone when the price cannot be read). When the transaction already exists give them in `attach_document`. Nothing readable: record the rest and say the list is missing |
| "أضف أصناف آخر فاتورة" | read the receipt in the chat (ask for it when it is not there), `list_transactions` to find it, `update_transaction` with `items` |
| "ناقصني عمليات" / "استورد رسائلي" | `import_bank_messages`, ask the user to open the app, then `import_status` and `start_here` |
| "what did the bank's message say" / an account or balance looks wrong | `list_messages` (by account or sender) |
| "a transaction is missing" / "what did you leave out?" | `list_unrecorded_messages`, then `record_unrecorded_message` or `dismiss_unrecorded_messages` |
| "review / confirm my bank messages" | `list_waiting_messages` (60), then one `review_messages` call for the page: category always, note when known |
| "delete this account" for a sender that is not a bank | `delete_account` (ask before `delete_transactions`) |
| "احذف هدف السفر" | `list_goals` then `delete_goal` |
| "ماذا في حساب الكاش؟" / "كشف حساب الكريمي هذا الشهر" | `get_account` (balance, in, out, its transactions) / `export_report` with `account`; every transaction belongs to an account |
| "أضف اليورو" / "ما عملاتي؟" / "احذف الجنيه من القائمة" | `set_currency` (on true / false) / `list_currencies`; recording in a currency adds it by itself, and one in use cannot be taken off |
| "أضف تصنيف هدايا" / "ما التصنيفات؟" | `add_category` / `list_categories`; a category is a built-in key or the user's own name |
| "من أين جاء دخلي؟" / "ما عمليات مصروفي هذا الشهر؟" | `list_transactions` with `counts_as` (`income` / `spending`), `currency` and `period`: exactly the rows behind that total |
| "ما الذي صرفته من الكاش؟" | `list_accounts` then `list_transactions` with `account` |
| "انقل هذه العملية إلى الكاش" | `update_transaction` with `account` (`"none"` takes it off) |
| "أوقف قراءة رسائل بنك كذا" | `list_banks` then `set_bank` |
| "شهري يبدأ يوم 27" / "غيّر اسمي" | `update_settings` (`get_settings` to read) |

## Dates

`from` is included, `to` is not. A day is `YYYY-MM-DD` in the user's local time. "This month" means
the user's own month, which may start on their salary day: leave the dates out and the tools use it.

## Where the records are

When linked over the internet, the tools read and change the records on the user's phone; a change shows there within
seconds while the app is open, otherwise when it next opens. If a tool answers that the app must be updated, say exactly
that: reading still works, and changes work after the update. When run on a computer, the tools work on the records file there.
Only the phone can read bank messages and show reminders.
