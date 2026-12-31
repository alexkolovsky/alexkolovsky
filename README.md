## Alex Kolovskiy · Software Engineer

I’ve been building software since 2011. Today, I build web and mobile apps, APIs and the systems that connect them. My projects include [InvoiceFoundry](https://kolovskiy.com/work/invoicefoundry/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=invoicefoundry), an invoicing tool for freelancers, and [Grinch Timer](https://kolovskiy.com/work/grinch-timer/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=grinch-timer), an iOS round timer for a kickboxing club in Lviv.

I specialize in ecommerce checkout, payments and subscriptions. I spent [nine years building and running CBDistillery’s ecommerce systems](https://kolovskiy.com/work/cbdistillery/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=experience) and [3,200+ hours supporting one WooCommerce store](https://kolovskiy.com/work/woocommerce-operations/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=woocommerce).

**[Discuss a project →](https://kolovskiy.com/contact/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=brief)** &nbsp; · &nbsp; [Run five checkout checks](https://kolovskiy.com/checkout-check/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=checklist) &nbsp; · &nbsp; [hi@kolovskiy.com](mailto:hi@kolovskiy.com)

<a href="https://alexkolovsky.github.io/checkout-inspector/">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/alexkolovsky/alexkolovsky/main/checkout-mobile.svg">
    <img src="./checkout.svg" alt="One order. Two purchases? Sample order TEST-42 has one payment. The browser sends sale-42 and the server sends retry-42." width="1040">
  </picture>
</a>

**[Try Checkout Inspector →](https://alexkolovsky.github.io/checkout-inspector/)** In the sample, change the server’s `event_id` from `retry-42` to `sale-42`. The mismatch clears. [View source](https://github.com/alexkolovsky/checkout-inspector)

<details>
<summary><strong>Would you refund this customer? See what I’d check first.</strong></summary>

I’d look for a second captured payment in the payment provider’s records. In this example there’s only one. The browser and server each reported the same purchase to Meta with a different event ID, so the sale could be counted twice.

For each purchase, I send the same event name and ID from the browser and the server. To test the fix, place two separate test orders. Each order should produce one counted purchase, and the two orders should have different IDs.

[Read the GA4 and Meta case study →](https://kolovskiy.com/work/purchase-tracking/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=answer)

</details>

### More from production

- **[A shopper opened Apple Pay but finished by card.](https://kolovskiy.com/work/wallets/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=wallets)** I used the payment method on the confirmed BigCommerce order to measure wallet adoption.
- **[A trial product was about to ship again.](https://kolovskiy.com/work/renewals/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=renewals)** I built a Laravel tool so staff could preview the next delivery and correct Ordergroove subscriptions in batches.

### Public projects

- **[Checkout Inspector](https://github.com/alexkolovsky/checkout-inspector)** compares GA4 and Meta events with test orders. Run `npx checkout-inspector demo` to try it locally.
- **[ShipCheck](https://github.com/alexkolovsky/shipcheck)** flags duplicate analytics tags, missing product currency and launch blockers. [Preview the HTML report](https://github.com/alexkolovsky/shipcheck/blob/main/docs/report.png).
- **[nvmpin](https://github.com/alexkolovsky/nvmpin)** keeps global CLI tools working across Node.js versions.

**[Tell me about your project →](https://kolovskiy.com/contact/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=footer)** Send a few lines about what you’re building or where you’re stuck. Please leave out customer and payment details.
