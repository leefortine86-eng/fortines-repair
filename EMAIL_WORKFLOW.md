# Fortine's Repair — Four-Stage Customer Email Templates

These are staff-operated templates for the required customer communication sequence in `AGENTS.md`. They are not a background email automation service. Copy the appropriate template into the shop's email account, replace every bracketed placeholder with verified information, and send from/to the appropriate real email address. Shop communication address: **Fortinesrepair@gmail.com**.

## Handling rules

- Send the four stages in order: Received / Checked In → Quote / Diagnosis → Repair Complete / Direct Payment Link → Shipped / Tracking.
- Never invent customer details, findings, approved work, totals, payment URLs, payment status, carrier, or tracking information.
- Use a real, manually generated, one-time Stripe Payment Link or secure direct checkout URL. Do not create fake links or collect card numbers by email.
- For diagnostic work, show the $25 diagnostic fee and its 100% repair credit as separate line items. Apply the credit once to repair costs only, never to shipping. If declined, explain that the fee is retained for bench troubleshooting, subject to applicable law.
- Customer pays inbound and outbound shipping. State the actual return-shipping amount before collecting it, and do not dispatch until required payment is verified as paid in Stripe.
- Get customer approval before starting quoted/custom work or adding charges.
- The 30-calendar-day response/payment/collection window runs from the applicable final notice. It does not automatically transfer ownership. Any disposition is subject to California law and required notices/procedures; do not automate disposal or sale.

---

## Stage 1 — Received / Checked In

**Subject:** Fortine's Repair — We Received Your [Controller Type]

Hello [Customer Name],

We received your [Controller Type] on [Date Received].

- Package condition: [Actual package condition]
- Items/accessories received: [Actual list]
- Issue reported: [Customer's description]
- Current status: [Inspection queue / next step]
- Estimated turnaround: [Realistic estimate, if known]

We will contact you with the next update. If diagnosis or a custom quote is needed, we will explain the findings and costs and request your approval before beginning that repair.

Please keep this email for your records. For questions, reply to this email or contact **Fortinesrepair@gmail.com**.

Fortine's Repair  
https://leefortine86-eng.github.io/fortines-repair/

## Stage 2 — Quote / Diagnosis

**Subject:** Fortine's Repair — Diagnosis and Repair Quote for Your [Controller Type]

Hello [Customer Name],

We completed the initial inspection of your [Controller Type].

**Findings:**  
[Describe verified diagnostic findings.]

**Recommended work:**  
[Describe the repair and parts.]

**Itemized quote:**
- Repair price: $[Repair Amount]
- Diagnostic fee paid: $25.00 [include only if charged]
- Diagnostic credit toward repair: -$25.00 [include only when the customer approves the repair]
- Return shipping: $[Actual Return Shipping Amount]
- Amount due for approval/payment: $[Correct Calculated Amount]

The $25 diagnostic fee is credited in full toward approved repair costs only; it is not applied to shipping. If you decline the recommended repair, the diagnostic fee is retained for bench troubleshooting time, subject to applicable law, and return shipping must still be arranged and paid.

**Please reply with one of the following:**
- “I approve the quoted repair of $[Approved Repair Amount].”
- “I decline the repair; please provide the return-shipping payment arrangement.”

We will not begin quoted/custom repair work or add unapproved charges without your approval. Customers are responsible for both inbound shipping and outbound return shipping.

Questions: **Fortinesrepair@gmail.com**

Fortine's Repair  
https://leefortine86-eng.github.io/fortines-repair/

## Stage 3 — Repair Complete / Direct Payment Link

**When to send:** After repairs are finished, tested, and calibrated, and before generating the return shipping label.

**Action required:** Manually verify the customer's approval and generate a direct, one-time Stripe Payment Link (never an invoice) for the approved repair total, minus any applicable $25 diagnostic credit, plus return shipping. Do not ship the device or provide tracking until payment is manually confirmed in Stripe.

**Subject:** Repair Complete – Direct Payment Link for Your [Controller Type] (Fortine's Repair)

Hi [Customer Name],

Your [Controller Type] repair at Fortine's Repair is complete and has passed post-repair testing and calibration.

**Summary:**
- **Approved Work:** [Repair / Upgrade Description]
- **Total Due:** $[Amount] (includes any applicable $25 diagnostic credit and return shipping)

**Complete Payment:**

Use this direct payment link to pay your balance: [Direct Stripe Payment Link]

Once payment is confirmed manually in Stripe, we will prepare your return shipment and send your tracking details in Stage 4. We will not generate the return shipping label, dispatch the device, or provide tracking before payment is confirmed.

Per our shop policy, devices left unpaid or unclaimed for 30 calendar days after the applicable notice remain subject to California legal safeguards and our 30-day unclaimed-device policy. The 30-day period does not automatically transfer ownership; any handling or disposition will occur only as permitted by California law and required notices and procedures.

Questions? Reply to this email or contact **Fortinesrepair@gmail.com**.

– Fortine's Repair

## Stage 4 — Shipped / Tracking

**Subject:** Fortine's Repair — Your [Controller Type] Has Shipped

Hello [Customer Name],

Your [Controller Type] has been dispatched.

- Carrier: [Actual Carrier]
- Tracking number: [Actual Tracking Number]
- Tracking link: [Direct Carrier Tracking URL]
- Dispatch date: [Actual Dispatch Date]

Carrier tracking scans can take up to 24 hours to appear. When your package arrives, please inspect the parcel and controller. Keep the packaging and contact us promptly if anything appears damaged or incorrect.

Thank you for choosing Fortine's Repair.

Fortine's Repair  
**Fortinesrepair@gmail.com**  
https://leefortine86-eng.github.io/fortines-repair/

---

## Operational checklist (staff use)

- [ ] Stage 1 sent with actual receipt date, package condition, and received-items list.
- [ ] Stage 2 sent when diagnosis/custom quote is needed; findings and totals checked; customer approval recorded before work.
- [ ] Stage 3 sent after repair/testing; Direct Stripe Payment Link reflects the approved amount and correct one-time diagnostic credit; return shipping is itemized.
- [ ] Stripe payment status independently verified before dispatch.
- [ ] Stage 4 sent only after dispatch with real carrier and tracking details.
- [ ] Final notice and customer communications retained for the 30-day policy record.
