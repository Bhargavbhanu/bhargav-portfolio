# Questions to answer before the real launch

Answer what you can; "not sure yet" is a fine answer. Costs below were checked in November 2026 and change often, so confirm on the linked pages.

## 1. Brand and business
1. What is the final brand name? ("YK" is a placeholder.) Is the .in or .com domain free, and the Instagram handle?
2. Do you have a logo and brand colours, or should they be designed?
3. Who is the legal owner: sole proprietor, partnership, LLP or private limited? (Needed for the bank account, payment gateway and WhatsApp.)
4. Is there a current account in the business name?
5. Is there an FSSAI registration or licence? Selling milk and curd in India needs one, and the number must be printed on packs.
6. Is there a GST registration? What GST rate applies to each product? (Ask your accountant; the demo rates are samples.)
7. Who writes the terms, refund policy and privacy policy? Payment gateways ask for these pages.

## 2. Products and pricing
8. Exact product list for day one, with pack sizes and prices.
9. Cow milk only, or buffalo too? Raw, pasteurised or boiled-and-chilled?
10. How much milk can the farmers supply per day at the start, and what is the maximum?
11. How much of it goes to curd? What is the curd shelf life?
12. Packaging: pouch, glass bottle (with deposit and return?) or cup?
13. Who takes real product photos?
14. Which seasonal products, and in which months?

## 3. Delivery
15. Which areas and PIN codes on day one? (Start with 2 or 3 nearby areas.)
16. Delivery window: is 5:30 to 7:00 AM realistic?
17. Who delivers: own riders, or a milk-route partner? How many stops per rider?
18. Is 6:00 PM the right cutoff for skips and next-day orders?
19. Delivery fee for one-time orders? Free above what amount?
20. What happens when nobody is home, or a pack leaks: refund, credit or replacement?
21. Is this weekend-only at first, or daily? (A daily milk subscription needs someone every day.)

## 4. Payments
22. Prepaid wallet (as in the demo), UPI autopay, or weekly/monthly bill?
23. Minimum wallet top-up? What happens when the balance runs out: hold the delivery or allow one day of credit?
24. Is cash on delivery needed at all?
25. Refunds: back to the wallet only, or to the original payment method?
26. Which gateway? Razorpay is the working assumption.
    - No setup fee and no annual fee. Standard domestic rate is 2% of each successful payment, plus 18% GST on that fee. New merchants currently get 0% for the first 90 days. Source: https://razorpay.com/blog/cheapest-payment-gateway-for-businesses-in-india/
    - Example: a Rs 500 top-up costs about Rs 11.80 in fees.
    - Needs: PAN, bank account, business proof, website with policy pages.

## 5. WhatsApp
27. Which phone number will be the business number? (It cannot stay on the normal WhatsApp app once moved to the API.)
28. Start with the free WhatsApp Business app and a chat button, or automated messages from day one?
29. Which automated messages: order confirmation, delivery done, low wallet balance, skip confirmation, offers?
    - Meta charges per delivered template message. In India, order and delivery updates ("utility") cost roughly Rs 0.115 to 0.145 each and promotional messages roughly Rs 0.86 to 1.09 each, plus GST and any provider fee. Sources: https://telecrm.in/blog/whatsapp-business-api-pricing/ and https://m.aisensy.com/blog/whatsapp-business-pricing/
    - Needs: Meta Business account, business verification, approved message templates.

## 6. Hosting and technology
30. Website only, or Android and iPhone apps too? (A mobile website that installs to the home screen is the cheapest start.)
31. Where to host? Working assumption: Vercel for the app and a managed Postgres database, with data stored in an India region. Both have free tiers for testing; check current paid pricing before launch.
32. Who pays for and owns the accounts: domain, hosting, Razorpay, Meta? (They should be in the owner's name.)
33. Login by mobile number and OTP? OTP SMS in India needs DLT registration and costs per SMS; WhatsApp OTP is an alternative.
34. Languages: English only, or Kannada and Hindi too?
35. Who maintains the app after launch, and what is the monthly budget for it?

## 7. Operations and people
36. Who are the admins, and who are the managers or supervisors?
37. When does the manager need the daily quantity report: right at cutoff, or earlier with an estimate?
38. Does the farmer payment need to be tracked in the app, or separately?
39. How are customer complaints handled, and by whom?
40. What does success look like in the first three months: how many households?

## 8. Launch
41. Target launch date?
42. Launch offer: free sample, first-week discount or referral credit?
43. How will the first 50 customers hear about it: apartment WhatsApp groups, flyers, friends?
