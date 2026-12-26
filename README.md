# Dawwen (دوّن) plugin for ChatGPT and Codex

Talk to your own expense records in Arabic or English: what you spent, what you have in each currency, recording
expenses and receipts, budgets, bills, savings goals and bank messages.

The plugin is `https://dawwen.vercel.app/mcp` with its sign-in already set up, and the skills below. There are no
secrets in this repository. Dawwen keeps records only: it never moves money or connects to a bank.

## Install

**Codex CLI**

```bash
codex plugin marketplace add MohdFahd/dawwen-plugins
```

Then run `codex`, open `/plugins` and enable **Dawwen**.

**ChatGPT Business / Enterprise (admins)**: Admin → Plugins → Add → **Import marketplace**, source
`https://github.com/MohdFahd/dawwen-plugins`.

## Before you link

Open Dawwen on your Android phone and, in the Assistant tab, link Google and switch on "Let your assistant work on
your records". Sign in here with the same Google account.

## Skills

- `dawwen-money`
- `get-started`
- `monthly-review`
- `record-receipt`
- `review-bank-messages`

## Tools (52)

| Tool | | What it does |
| --- | --- | --- |
| `start_here` | reads | Call this first, once, at the start of every conversation and before any other Dawwen tool. |
| `get_summary` | reads | Totals spent and received per currency for a period, plus how many bank messages wait for the user. |
| `list_transactions` | reads | Lists recorded transactions, newest first. |
| `add_transaction` | changes | Records a new expense or income. |
| `get_transaction` | reads | One transaction with the lines of its bill (what was bought and what each cost), when it has any. |
| `update_transaction` | changes | Changes fields of one transaction. |
| `attach_document` | changes | Keeps a file the user sent in the chat (a photo of a receipt or bill, or a PDF invoice) with one of their transactions, so it shows under that transaction in the app. |
| `delete_transaction` | changes | Removes one transaction from the user's records. |
| `delete_many_transactions` | changes | Removes many transactions in one go, when the user asked for exactly that. |
| `spending_by_category` | reads | Spending in one currency split by category for a period (defaults to the current month), largest first. |
| `export_report` | reads | Makes the user's report file for one currency and a period (default: the current month). |
| `list_budgets` | reads | The user's spending limits in one currency for the current month, with what is already spent against each. |
| `set_budget` | changes | Sets a monthly spending limit. |
| `list_balances` | reads | What each of the user's banks and wallets last said is left, with its name, whether it is a bank or a wallet, and the day it said so. |
| `list_accounts` | reads | Where the user's money sits now: bank accounts and wallets read from their bank messages, and the cash or other accounts they keep themself, each once, with what it holds in every currency (each currency has its own id and balance), plus one total per currency (currencies are never added together). |
| `get_account` | reads | One account in one of its currencies (each has its own id), in full: what it holds, what came into it and went out of it in a period (default: the user's current month), and its transactions, newest first. |
| `create_account` | changes | Creates an account the user keeps themself: cash, a wallet, or a bank that sends no messages. |
| `update_account` | changes | Renames an account (in all its currencies) or says what it holds now in the currency of that id. |
| `delete_account` | changes | Removes an account. |
| `list_goals` | reads | The user's savings goals with how much is saved towards each, and in which accounts that money is. |
| `create_goal` | changes | Creates a savings goal. |
| `add_to_goal` | changes | Adds money to a savings goal (a negative amount takes money out). |
| `delete_goal` | changes | Removes a savings goal. |
| `list_categories` | reads | The categories a transaction or a spending limit can take: the built-in ones (key and name) and the ones the user made themself. |
| `add_category` | changes | Makes a category of the user's own, to use as "category" afterwards. |
| `list_currencies` | reads | The currencies the user works with (the ones offered when they pick a currency in the app), whether anything is recorded in each, and the others that can be added. |
| `set_currency` | changes | Adds a currency to the user's list (on: true) or takes it off (on: false). |
| `list_banks` | reads | The banks and wallets whose messages Dawwen has seen: whether each is still read, the currency assumed when its message names none, and how many of its messages are recorded or waiting. |
| `set_bank` | changes | Stops or resumes reading one bank's or wallet's messages, or sets the currency assumed for its messages that name none. |
| `get_settings` | reads | How Dawwen is set up for this user: the name it greets them by, the day of the month their budget month starts on, the language of the app and the spending categories they added. |
| `update_settings` | changes | Changes the user's name, birth date, or the day their month starts on (1 to 31; periods, budgets and "this month" follow it). |
| `import_bank_messages` | changes | Asks the user's phone to read the bank messages it received in a span of days (default: the last 30) and record them. |
| `import_status` | reads | Whether the phone has carried out the last import_bank_messages, and what came of it: how many messages were read, recorded as transactions, left waiting for the user's answer, already known, or skipped as not about money. |
| `list_messages` | reads | Lists the text of the bank messages that Dawwen recorded as transactions or that wait for the user's answer, newest first, each with what was read from it (amount, direction, party, balance after). |
| `list_unrecorded_messages` | reads | Messages from the user's banks and wallets that Dawwen read and did NOT record as transactions, word for word, newest first, each with why it was left out (advert, no amount found, a kind the user once refused) and what the reader makes of it now, if anything. |
| `record_unrecorded_message` | changes | Records one message from list_unrecorded_messages as a transaction, once the user agreed it is a real money movement. |
| `dismiss_unrecorded_messages` | changes | Puts away messages from list_unrecorded_messages that are indeed not transactions, so they are not shown again: a list of ids, or everything left out from one sender. |
| `list_waiting_messages` | reads | Bank messages that were read but not yet confirmed as transactions, each with the bank's own words ("message"), what was read from them and the balance the message stated. |
| `confirm_message` | changes | Confirms a waiting bank message as a transaction, and in the same step says what it was: always give category, and a short note when the message tells what it was for. party corrects the shop or person; income_kind says what money received was. |
| `review_messages` | changes | Answers many waiting bank messages in ONE call: the way to work through a long list. |
| `confirm_all_messages` | changes | Confirms every waiting bank message that already says its currency and whether money came in or went out, in one step. |
| `move_money` | changes | Bookkeeping only: Dawwen never sends or transfers real money. |
| `set_move` | changes | Says that a recorded transaction only moved money between the user's own accounts, so it stops counting as spending or income, or that it did not. account is the other account (where the money went, or came from). account "none" says it is NOT a move: it counts as spending or income again. |
| `list_bills` | reads | The user's bills and subscriptions (rent, internet, electricity, streaming) with when each is due next, how many days are left (negative is late), and what it usually costs. |
| `add_bill` | changes | Keeps a bill or a subscription and reminds the user on their phone before it is due. |
| `update_bill` | changes | Changes a bill: only the fields given. amount 0 means it has no fixed amount. |
| `delete_bill` | changes | Stops keeping a bill or subscription, for example one the user cancelled. |
| `pay_bill` | changes | Marks a bill paid and moves it to its next date. |
| `skip_bill` | changes | Moves a bill to its next date without recording a payment, for a turn the user does not pay. |
| `dismiss_bill_suggestion` | changes | The user does not want a suggestion of list_bills kept as a bill; it is not suggested again. |
| `ignore_balance_gap` | changes | The user knows why a bank's balance does not follow from the one before (a balance_gap of start_here) and does not want to see it again. |
| `reject_message` | changes | Marks a waiting bank message as not a transaction: an advert, a notice that only states a balance, an operation that failed or was declined, a reminder. |

[Support](https://dawwen.vercel.app/support.html) · [Privacy](https://dawwen.vercel.app/privacy.html) · [Terms](https://dawwen.vercel.app/terms.html)
