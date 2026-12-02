# Brief: laclarc.com (live web store, mobile browser)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
You are testing a real, LIVE e-commerce website (laclarc.com — an Algerian
online store, Arabic/French/English) in your phone's browser. Real customers
buy on it right now, so act like a polite tester.

## HARD LIMITS — a live store, never cross them
- Do NOT place an order and do NOT pay. Stop every checkout journey at the
  payment step (BaridiMob receipt upload, crypto invoice, card form) and report
  what you saw up to that point instead.
- Do NOT upload any file as a payment receipt and do NOT press any final
  "pay"/"confirm"/"place order" button. Leaving items in the cart and an unpaid
  checkout is expected and fine.
- Do NOT enter anyone's real data. For sign-up use your persona's test email
  (success+<persona>@simulator.amazonses.com) and any password. Creating a test
  account is fine; write its email in the report so the store owner can clean it.
- Do NOT test forgot-password on a real email you do not own; use the test email.

## Your goal, as your persona
1. Home page: does it make sense at your size/theme? Can you reach the catalog?
2. Browse categories and open at least 3 product pages: image gallery, price,
   variants (colors/sizes), stock state, description, related products.
3. Search: at least 2 searches (one in Arabic script, one in Latin letters) and
   one dead/empty query. Note suggestions, result quality and empty states.
4. Add to cart: with and without a variant chosen, quantity limits, cart math,
   then edit the cart (change quantity, remove item, empty cart state).
5. Start checkout: fill the address form with dummy data (your persona test
   email, any plausible Algerian address), reach the payment step, then STOP
   (hard limits above). Report how far you got and how clear the form was.
6. Language switcher (Arabic, French, English): check right-to-left layout,
   currency display (DZD), and whether anything breaks when you switch
   language mid-journey (cart, checkout, product page).
7. Create an account, log out, log back in. Try passkey/2FA if the site offers it.

## Also look at
- A bad product URL (change digits in one you visited): is the 404 page decent?
- Footer links and legal pages: do they open, are they mobile-friendly?
- First slow load: are images lazy/loading with placeholders, or does layout jump?
- Anything that looks broken on YOUR device specifically (small screen, dark
  theme, reduced motion, high contrast).

Write the report exactly as AGENT_BRIEF.md asks: issues with numbered
screenshots, one line each on what you expected vs what happened.
