## Alex Kolovskiy · Ecommerce engineer

I help store teams fix checkout failures, recover subscriptions and track what customers actually paid for. I spent [nine years building and running CBDistillery’s ecommerce systems](https://kolovsky.dev/work/cbdistillery/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=experience) and [3,200+ hours supporting one WooCommerce store](https://kolovsky.dev/work/woocommerce-operations/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=woocommerce).

**[Discuss a project →](https://kolovsky.dev/contact/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=brief)** &nbsp; · &nbsp; [Run five checkout checks](https://kolovsky.dev/checkout-check/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=checklist) &nbsp; · &nbsp; [hi@kolovsky.dev](mailto:hi@kolovsky.dev)

[![One order. Two purchases? Sample order 1042 has one payment, but the browser reports purchase-1042 and the server reports purchase-9817.](./checkout.svg)](https://alexkolovsky.github.io/checkout-inspector/)

**[Try Checkout Inspector →](https://alexkolovsky.github.io/checkout-inspector/)** Change the server ID to match the browser ID and watch the mismatch clear. [View source](https://github.com/alexkolovsky/checkout-inspector)

<details>
<summary><strong>Would you refund this customer? See what I’d check first.</strong></summary>

I’d look for a second captured payment in the payment provider’s records. In this example there’s only one. The browser and server each reported the same purchase to Meta with a different event ID, so the sale could be counted twice.

I used the same event name and ID for both reports of each purchase. To test the fix, place two separate test orders. Each order should produce one counted purchase, and the two orders should have different IDs.

[Read the GA4 and Meta case study →](https://kolovsky.dev/work/purchase-tracking/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=answer)

</details>

### More from production

- **[A shopper opened Apple Pay but finished by card.](https://kolovsky.dev/work/wallets/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=wallets)** I used the payment method on the confirmed BigCommerce order to measure wallet adoption.
- **[A trial product was about to ship again.](https://kolovsky.dev/work/renewals/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=renewals)** I built a Laravel tool so staff could preview the next delivery and correct Ordergroove subscriptions in batches.

### Public projects

- **[Checkout Inspector](https://github.com/alexkolovsky/checkout-inspector)** compares GA4 and Meta events with test orders. Run `npx checkout-inspector demo` to try it locally.
- **[ShipCheck](https://github.com/alexkolovsky/shipcheck)** flags duplicate analytics tags, missing product currency and launch blockers. [Preview the HTML report](https://github.com/alexkolovsky/shipcheck/blob/main/docs/report.png).
- **[nvmpin](https://github.com/alexkolovsky/nvmpin)** keeps global CLI tools working across Node.js versions.
- **[Frutiger Aero Playroom](https://github.com/alexkolovsky/frutiger-aero-playroom)** is a playable tour of 2000s web design built with Astro and Three.js.

**[Need an engineer for your store?](https://kolovsky.dev/contact/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=footer)** Send the platform, what you expected and what happened. Please leave out customer and payment details.
