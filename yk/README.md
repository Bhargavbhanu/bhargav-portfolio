# YK Farm to Home (demo)

Clickable demo of a farm-to-home milk and curd subscription app for Bengaluru.
"YK" is a placeholder brand name.

**Live demo:** https://bhargavbhanu.github.io/bhargav-portfolio/yk/

## What you can try

- **Customer:** check delivery by PIN, browse products, buy once or subscribe, skip tomorrow's delivery before the 6:00 PM cutoff, pause or resume, wallet top-up, discount codes (`FRESH50`, `VILLAGE10`), receipts, cancel and refund.
- **Manager:** daily quantity report per delivery date, with milk (litres) and curd (kg) totals, skips subtracted, copy as CSV.
- **Admin:** products, orders, subscriptions, customers, payments, banners and popups, discount codes, delivery areas and cutoff time.

Use the dark strip at the top to switch role and to move the demo clock (set 7:30 PM to see the skip lock).

## What is simulated

- All data is sample data stored in your own browser. Nothing is shared between devices.
- Payments are simulated. No money moves; Razorpay is not connected.
- WhatsApp messages are previewed, not sent.
- Sign-in code is always `123456`.

## Next step

The production build is planned as Next.js + Postgres + Razorpay. The decisions needed before that are in [docs/launch-questions.md](docs/launch-questions.md).
