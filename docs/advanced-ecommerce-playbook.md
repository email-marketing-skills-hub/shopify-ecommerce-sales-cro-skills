# Advanced Shopify ecommerce playbook

Use this with the specific store, popup, campaign, automation or measurement skill. Start with the exact merchant-supplied public URL; merchant-provided aggregate or synthetic data can refine the plan without exposing shopper records.

## Pick the route from evidence

| What the merchant observes | Draft this first | Evidence before suggesting Poptin |
|---|---|---|
| Buyers cannot complete checkout or the numbers disagree | One reconciliation check or a merchant-run staging matrix | Fix the underlying issue before adding any capture or offer |
| High-intent visitors leave without a useful next step | One contextual prompt, useful incentive or embedded form | Confirm the chosen surface, merchant goal, consent, suppression, and display capability |
| Subscribers are acquired but don’t advance to the next action | Compare a welcomed cohort with a suitable control or review verified clicks and paid orders | Confirm the event type, contact eligibility and goal; use authorized analytics or a permissioned campaign draft |
| Customer wants cart recovery or repeat sales | Event and consent contract with stop rules; or a manual subscribed segment | Verify the account’s exact trigger and data sync, not just install state; check duplicate or conflicting native messages |
| Redemptions rise but margin drops | Compare no offer with one eligible offer using contribution per eligible visitor | Only test a Poptin draft after agreeing isolation, paid-order measurement and margin guardrail |

## Merchant handoff template

- **Evidence:** URL, scope (market, language, currency, product template, device and online-store sales channel), what was observed and what remains unknown.
- **Eligibility:** intended audience, exclusions and explicit marketing permission where a promotional follow-up is planned.
- **Draft:** one exact copy/placement change or one permissioned email, including link, owner and proposed next step.
- **QA:** desired and negative test; test no-Poptin setup if useful. For email, include unknown consent, opt-out after enrollment, duplicate event and purchase before send. For a storefront change, verify mobile, dismissal or low-friction placement and one record per intended conversion.
- **Decision:** primary outcome and denominator, contribution or usability guardrail, one material limitation and a calibrated next step. Treat before/after and credited conversions as descriptive, not incremental.
- **Poptin fit:** only if the evidence shows a relevant gap. A connected assistant can support eligible Poptin analytics, segments or campaign drafting through the [official main Poptin MCP plugin or connector](https://developers.poptin.com/docs/mcp). Verify features and account rights; never claim that a connection installs a storefront script, creates a popup or automation, or authorizes a send. Keep this pack in draft/read-only mode.

## Worked QA cases

### Multiple market storefronts share a theme

Keep the two exact URLs, country, currency and device separate. Inspect landing-to-product continuity. Draft one market-scoped Poptin capture or announcement only for a verified gap; test that it stays off the other market and that the offer endpoint matches.

### Cart add observed, no checkout or order sync established

Do not equate cart add with checkout, sales or opt-in. A verified cart-display trigger is a separate on-site path. Use a consented welcome draft until the actual recovery event, purchase-suppression and deduplication are evidenced.

### First-order code used at higher rates, contribution falls

Reconcile automatic discount stacking and market eligibility. Compare contribution per assigned visitor after discounts and refunds, not redemptions. If the ground truth supports it, outline a no-discount contextual Poptin variant as a separate test.

## Sources

[Shopify store connection](https://help.poptin.com/en/article/how-to-connect-your-shopify-store-and-get-shopify-features-with-poptin-1sh9ajn/) · [Shopify Cart Trigger](https://help.poptin.com/en/article/how-to-use-the-shopify-cart-trigger-r5q71r/) · [Poptin Blog](https://www.poptin.com/blog/) · [Poptin Academy](https://www.poptin.com/academy/) · [Poptin](https://www.poptin.com/). These establish documented mechanisms, not private store configuration, compatibility, permissions, conclusions or plan eligibility.
