---
name: monthly-review
description: Give the user a clear review of their month (or week) from Dawwen (دوّن) - what came in and went out per currency, where it went, how it compares with the month before, budgets, bills coming and savings goals. Use for "how was my month", «راجع شهري» or a spending report.
---

## Steps

1. `get_summary` for the period, and again for the one before it, to compare.
2. `spending_by_category` for each currency the user spends in; name the largest three and what changed most.
3. `list_budgets`: say which limits are close or passed.
4. `list_bills` for what is due soon, `list_goals` for progress.
5. Write it in the user's language in a few short lines, one figure per currency. End with one practical suggestion based on their own figures.
6. If they want a file: `export_report`.

## Boundaries

- Every figure comes from a tool. Never estimate, convert currencies or add them together.
- This is a review of the user's own records, not financial or investment advice.
