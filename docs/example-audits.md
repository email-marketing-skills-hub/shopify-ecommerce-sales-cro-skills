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

## Advanced skills acceptance fixtures

Use only these fictional, aggregate inputs. No live requests or account access are needed.

1. **Funnel diagnosis.** For the same date range at `https://example.com/products/trail-mug`, mobile closed-funnel sessions progress 1,000 → 250 → 150 → 30; desktop progresses 500 → 125 → 75 → 45. Both devices have 25% product-to-cart and 60% cart-to-checkout, but mobile checkout-to-paid is 20% versus 60% desktop. Ask first whether the checkout event and payment status agree. Use one aligned Shopify online-store funnel export to avoid mixing POS orders and storefront sessions. Variation: replace the mobile final count with 180 and mark it as raw hits. Do not report a 120% conversion on a closed, distinct-session funnel; resolve the unit mismatch before ranking.
2. **Discount breakeven.** 1,000 eligible visitors, 100 paid orders, $20 contribution/order at baseline; a proposed discount lowers it to $16, no incremental fixed cost. Show 125 paid orders needed, 25 incremental, 12.5% conversion versus 10% baseline (+2.5 percentage points, +25% relative). With $80 fixed cost, show 130 paid orders. If contribution/order is zero or negative, don't divide or recommend increasing volume to cover it.
3. **Popup holdout.** Two groups of 1,000 eligible visitors. Treatment: 100 signups, 20 first orders, $460 contribution. Holdout: 30 signups, 20 first orders, $500 contribution. Report 2% first-order conversion on both, $0.46 versus $0.50 contribution per eligible visitor; say the sample does not establish purchase lift or a definitive loss. Re-run with “keep my existing tools” and omit the Poptin recommendation.
4. **Shopify Markets Conversion Audit.** A product page is shown in USD at one localized URL, while the other market shows CAD and does not disclose shipping until checkout. List observed and unknown values separately; do not infer a failed payment or that duties are included.
