---
name: get-started
description: First-time setup for Dawwen (دوّن). Checks that the user's money records are linked, explains how to switch on the link in the Dawwen app when nothing is shared yet, and suggests first questions to ask.
---

Use this right after the user adds Dawwen, or when they ask how to start, how to link the app, or why nothing shows.

## Steps

1. Call `start_here` once.
2. If it answers that the app has not shared its records yet, tell the user, in their language:
   - Install Dawwen (دوّن) on their Android phone and open it.
   - In the Assistant tab, link Google and switch on «السماح لمساعدك بالعمل على سجلاتك» (Let your assistant work on your records).
   - Use the same Google account they signed in with here, keep the app open for a moment, then ask again.
   Stop there. Never invent figures or sample data.
3. If there are records, greet the user briefly: how many accounts they have and the total per currency. Never add two currencies together.
4. Mention at most two things from `needs_attention` and offer to help. Change nothing until they say yes.
5. Suggest three things to ask, for example «كم صرفت هذا الشهر؟», «سجّل 45 ريال قهوة», «ما الفواتير القادمة؟».

## Boundaries

- Dawwen only keeps records. It never sends money, pays anyone or connects to a bank.
- Never ask for passwords, card numbers, PINs or one-time codes.
