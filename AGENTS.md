# Fortine's Repair — Agent Operating Rules

This document is the source of truth for future code changes, website content, checkout flows, forms, and customer email templates in this repository. Follow these rules consistently. Do not introduce conflicting prices, payment methods, shipping terms, or workflow steps.

## 1. Diagnostic Fee

- Charge a **$25 diagnostic fee** when a diagnostic inspection is required.
- If the customer approves the recommended repair, credit **100% of the $25 diagnostic fee** toward the total repair cost.
- If the customer declines the repair, the diagnostic fee is retained for bench troubleshooting time, subject to applicable law and any customer-facing terms.
- Show the diagnostic fee and its credit as separate, transparent line items in quotes and invoices. Never subtract the credit twice or apply it to shipping.

## 2. Two-Way Shipping

- The customer pays **inbound shipping** to Fortine's Repair.
- The customer also pays **outbound/return shipping** back to the customer.
- Communicate return shipping cost before collecting payment for return shipment.
- Collect the required return-shipping payment before dispatch.
- Recommend tracked shipping and suitable packaging; recommend insurance for valuable devices.
- Do not describe shipping as free or included unless a specific written promotion explicitly says so.

## 3. Controller Repair Rates

Use these standard controller service rates in website pricing, quotes, forms, and related scripts:

| Service | Standard rate |
| --- | ---: |
| Single-stick repair | **$30** |
| Dual-stick repair | **$45** |
| TMR stick upgrade | **$55–$65** |

- The TMR price is a range; state the applicable price clearly before checkout based on the requested service/device.
- Do not silently change these rates or substitute other controller prices.
- If a requested repair is outside these listed services, mark it as a custom quote and obtain customer approval before beginning work.
- These controller rates do not replace separately listed rates for other device services.

## 4. Required Four-Stage Customer Email Workflow

Customer communications must follow these four stages, in order:

1. **Received / Checked In** — Confirm device arrival, date received, package condition, and items/accessories received. Explain the next step and provide a realistic estimated turnaround when known.
2. **Quote / Diagnosis** — For diagnostic or custom-quote work, describe findings, required repair, itemized costs, the $25 diagnostic credit, and return shipping. Obtain the customer's approval before repair work begins. If declined, explain the diagnostic fee and arrange paid return shipping.
3. **Repair Complete / Stripe Invoice** — Confirm work completed and testing performed. Send the Stripe invoice or secure Stripe checkout link for any remaining approved balance and return shipping. Clearly state that dispatch occurs after required payment clears.
4. **Shipped / Tracking** — Confirm carrier, tracking number, and direct tracking link. Advise that carrier scans may take up to 24 hours to appear and provide receiving/inspection guidance.

- Use the customer's name, device model, actual findings, approved work, real invoice amount, and actual tracking information. Never invent these details.
- Do not send a repair-complete notice that implies the device has shipped; shipping confirmation is the separate fourth stage.
- Flat-rate repairs may not need a custom diagnosis quote, but the customer must still receive the relevant stage updates and payment/approval information.

## 5. Thirty-Day Unclaimed Device Policy

- The customer must be clearly notified when a diagnostic is complete or a repair is ready, including any amount due or return-shipping arrangement needed.
- The shop's stated policy is a **30-calendar-day** response/payment/collection window following the applicable final notice.
- Any handling, storage charges, disposal, recycling, sale, or other disposition of an unclaimed device must occur **only as permitted by applicable California law**, including all legally required notices, waiting periods, and procedures.
- Never state or imply that the passage of 30 days automatically transfers ownership or gives the shop an unconditional right to sell, recycle, or dispose of a device.
- Keep records of customer notices and communications. If legal requirements are uncertain, do not automate disposition; escalate for review.

## 6. Payments — Stripe Only

- **Stripe is the required payment processor** for customer invoices and checkout links.
- Use approved Stripe-hosted checkout/invoice flows; do not collect or store raw card numbers, security codes, or other payment credentials in website forms, email, repository files, or logs.
- Display clear itemized amounts: repair price, diagnostic fee/credit where applicable, and return shipping.
- Verify payment status through Stripe's trusted integration before marking an invoice paid or dispatching a device. A customer-provided screenshot or email alone is not payment verification.
- Do not introduce PayPal, Square, cash-app links, or another processor into the standard payment flow without an explicit business-owner instruction.

## 7. Implementation and Consistency Requirements

Before changing any website page, component, form, checkout flow, or email template:

1. Read this file and inspect the existing implementation.
2. Reuse and update existing policy/pricing sections instead of adding duplicate sections or duplicate policy text.
3. Keep wording, displayed prices, calculations, validation, and email automation consistent with this document.
4. Require explicit customer approval before starting custom repair work or adding charges beyond the approved quote.
5. Do not invent payment URLs, Stripe product/price IDs, shipping addresses, contact details, repair findings, or tracking numbers. Use clearly marked configuration placeholders when actual values are unavailable.
6. Preserve mobile responsiveness, accessible labels, readable contrast, and clear customer-facing totals.
7. If a requested change conflicts with this document, stop and ask the business owner which rule should take precedence rather than silently changing policy.

## Business Contact

- Business: **Fortine's Repair**
- Email: **Fortinesrepair@gmail.com**
- Website: https://leefortine86-eng.github.io/fortines-repair/
