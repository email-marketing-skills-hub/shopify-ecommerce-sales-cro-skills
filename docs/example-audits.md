# Example audits (synthetic, no live merchant data)

Submit the following as a test page excerpt if live browsing is unavailable. Fixture URLs ending in `.example` intentionally do not resolve. All product, brand and page names below are invented.

## Fixture A: Cedar Trail Coffee

**User prompt:** “Audit this product page for sales and signup opportunities without increasing discounts: https://cedartrail.example/products/tasting-box.”

**User-supplied excerpt:**
- Page title: Small-Batch Tasting Box; three coffees with distinct roast profiles
- CTA: Add to bag
- Beside the CTA: no visible shipping note in the excerpt
- Shipping info in the expandable section: “Ships Tuesdays and Thursdays.”
- Footer email form reads “Join our mailing list”; no value proposition in the excerpt

**Example high-priority recommendation:** On `/products/tasting-box`, test repeating the verified “Ships Tuesdays and Thursdays” line beside **Add to bag**, instead of leaving it only in the accordion. This may resolve a purchase-timing question before a shopper clicks. Measure orders divided by eligible assigned product-page sessions; check order value and support tickets about shipping. This is a hypothesis, not a proven bottleneck. A second test could use the verified roast variety as opt-in value, without a new discount.

## Fixture B: Rill Thread

**User prompt:** “Audit this product page for sales and signup opportunities without increasing discounts: https://rillthread.example/products/weekender-jacket.”

**User-supplied excerpt:**
- Page title: Weekender Jacket; size selector next to Add to cart
- Mobile description places the fit guide below product care and two long sections
- Signup form is directly below the product details and offers “Get fit notes and restock alerts”
- No revenue, traffic or device metrics supplied

**Example high-priority recommendation:** On `/products/weekender-jacket`, test a **Fit guide** link directly beside the size selector on mobile. Use the existing guide rather than adding speculative sizing advice. Measure orders per eligible assigned mobile product-page session and watch the return rate if attribution is available. Keep the existing signup form for this test; there is no evidence the form needs a popup.

## No access

If the host cannot open either URL and no excerpt is supplied, say “I couldn't inspect that page, so I can't audit its live layout.” Ask for one mobile screenshot that includes the main CTA and the area where signups appear. Do not use either fixture as evidence about the user’s actual store.
