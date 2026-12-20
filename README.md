# Link My Books Shopify Xero integration: what it costs, which plan fits, and how payouts reach your bank feed

Link My Books turns every Shopify payout into a summary entry in Xero whose total matches the deposit in your bank account, which is what makes reconciliation a click instead of an afternoon with a CSV export. There is a 14-day free trial that asks for no card, and the Lite plans on the Shopify App Store start at **$21 per month for 200 orders**, billed in USD every 30 days. What follows covers the full plan line-up, a pricing discrepancy between the two app stores that you should know about before you buy, what the tool does that a generic Shopify-to-Xero feed doesn't, the setup steps, and the cases where you should keep your money.

## Quick pick

> Selling only on Shopify and shipping under 200 orders a month? Start on Starter 200 Lite at $21 and spend the trial checking that the payout splits land in the accounts you expect. Multiple channels, or more than 1,000 orders a month, and the decision becomes about order volume plus how many sales-channel connections you need.
>
> 👉 [See current Link My Books plans and open the free trial](https://linkmybooks.com/pricing?fpr=li-1b8bfa)

## The plans: what's published, and where the two app stores disagree

The Shopify App Store lists four tiers, all in USD with recurring charges billed every 30 days.

| Plan | Orders per month | Price (USD, per 30 days) | Suits | Link |
| --- | --- | --- | --- | --- |
| Starter 200 Lite | 200 | **$21** | One Shopify store, part-time or side-business volume | [Check price](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| 1K Lite | 1,000 | **$41** | A store doing steady daily orders | [Check price](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| 5K Lite | 5,000 | **$60** | Established store, possibly two channels | [Check price](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| 10k Lite | 10,000 | **$100** | High-volume or multi-channel seller | [Check price](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |

Now the part that will confuse you if you only read one listing. The Xero App Store shows a different set of six tiers, and it publishes no prices at all:

- 500 orders/mo, 1 sales channel connection
- 1,000 orders/mo, 1 sales channel
- 5,000 orders/mo, 2 sales channels
- 10,000 orders/mo, 5 sales channels
- 20,000 orders/mo, 5 sales channels
- 30,000 orders/mo, 10 sales channels, with larger plans available on request

The names don't match either. Shopify shows "Lite" suffixes; Xero shows bare order bands. The cheapest entry point differs (200 orders versus 500 orders), and there are two tiers on the Xero side, 20,000 and 30,000, with no Shopify equivalent. Every band on both listings includes COGS tracking and financial analytics, and the marketplace list runs Amazon, eBay, Etsy, TikTok, Walmart, Square and Temu alongside Shopify and WooCommerce carts.

I'm not going to stitch those two sets into one confident price table, because doing so would invent a $21-to-500-orders equivalence that neither page states. Treat the Shopify figures as the current published USD prices, treat the Xero page as the current published channel limits, and confirm the combination you want on the pricing page before you commit.

👉 [Compare all Link My Books tiers on the official pricing page](https://linkmybooks.com/pricing?fpr=li-1b8bfa)

One gap worth flagging: neither app listing mentions a refund policy, and neither does the integration page. The 14 days are your evaluation window, so use them on a real month of data rather than a test order.

## What a payout entry actually looks like in Xero

Each Shopify payout becomes a single summary invoice. Inside it, the gross is broken into sales, refunds, fees and taxes, and the net equals the bank deposit to the penny. Attach the settlement report and the bank reconciliation becomes a match rather than a judgement call.

Getting this wrong in a manual workflow is common. Recording payouts as gross revenue overstates income and mistimes it, because Shopify settles days after the sale and nets out fees, refunds and shipping. Recording cost of goods sold when you bought the stock rather than when you sold it distorts margin. Link My Books' own site says that since 2018 it has worked with 8,000+ e-commerce sellers and found upwards of 75% of them making some form of accounting mistake. That is a vendor's own statistic with no methodology attached, so take it as a pitch rather than a survey.

You can choose how entries arrive. Per-payout posting (AutoPost) is the most accurate route for reconciliation, and their documentation says as much. Daily, weekly and monthly summaries are also available if you'd rather keep the ledger quiet, plus a fully manual mode.

## Where it differs from Xero's own Shopify connection

Link My Books' blog states that the official Shopify app "often posts incomplete or incorrect data, requiring constant manual checks." That claim comes from a company selling an alternative to it, so weigh it as marketing, not as an independent test. What can be checked is what the tool itself does:

**Tax handling.** UK VAT, US Sales Tax and Australian GST rules apply per transaction, with buyer location and product type driving the rate, which matters if you're on OSS in the EU. Product Groups let you split standard, reduced and zero-rated goods so each gets its own treatment, and the Guided Tax Wizard handles as many VAT registrations as you hold. US sellers get figures that tie back to 1099-K statements.

**Multi-currency.** Settlements in other currencies post to Xero in the original currency rather than a converted home-currency figure. This requires a Xero subscription with multi-currency enabled, which is a plan-level setting, not something the app can switch on for you.

**COGS tracking.** The cost of the goods sold in each payout syncs alongside the revenue, so gross margin in Xero reflects what you actually paid for stock rather than a periodic estimate.

**Account mapping and tracking categories.** You map income, fee and tax lines to your own chart of accounts, and you can attach Xero tracking categories by platform, gateway or location. Accountants can save a mapping template and reuse it across clients, which is where the hourly saving really shows up.

**Deferred revenue** is a paid add-on rather than part of any plan. If you sell on Amazon, where transactions settle and release over time, you'll need it to keep period reporting straight. The listings don't publish its price.

Access is read-only on the Shopify side, the company says Shopify audits it regularly, and infrastructure sits on Google Cloud and Cloudflare. Shops in any country are supported, and the app interface is English only.

## Setup: five steps, three traps

The integration is quick. Link My Books' own guide puts it under 15 minutes, and the flow is:

1. Start the free trial by signing in with your Xero account. No card, no separate password.
2. Authorise Xero. Your chart of accounts and tax rates pull through for mapping.
3. Connect Shopify using the shop name and your `yourstore.myshopify.com` address, then approve the read-only install in Shopify.
4. Confirm account mappings and tax settings, including product groups if you sell mixed-rated goods.
5. Turn on your sync mode, let the first payout post, and match it to the bank in Xero.

The traps sit inside those steps rather than in a separate chapter of the manual.

**History is capped during the trial.** The free period imports the last 90 days of settlements. Once you're on a paid plan you can go back up to 24 months, depending on which plan you're on. If you're migrating a year of books, plan for that limit and budget the time.

**Multi-currency needs the right Xero plan.** If you sell in more than one currency and your Xero subscription doesn't include multi-currency, the foreign-currency posting has nowhere to go. Check that before you start, not after.

**Decide the sync mode early.** Backfilling is easier than unpicking duplicate summary entries, so pick per-payout or summary posting before the first import rather than after.

Support is included: the website says every plan gets a free bookable onboarding call, live chat and email, and that additional users can be added so your accountant can work inside the account. The Xero listing describes 1:1 calls as an option aimed at larger merchants and accountants, which reads slightly differently. Either way, the team states plainly that it can't give tax or accounting advice.

👉 [Start the 14-day trial and connect your first store](https://linkmybooks.com/pricing?fpr=li-1b8bfa)

## How it's rated, and by how many people

The Xero App Store shows **5.0 out of 5 from 614 reviews**, with the app listed for seven years and a page date of March 2019. The Shopify App Store shows **4.5 out of 5 from 44 reviews**. Published reviews on the Xero side describe the app running quietly in the background after setup, saving reconciliation time, and support answering quickly and like a human; one reviewer calls it a must-have for Amazon and TikTok sellers. That's a handful of voices, not a consensus, and the Shopify review count is small enough that a couple of bad weeks could move it. The company's own site claims a 4.99/5 customer rating, which doesn't correspond to either marketplace figure.

On scale, the two sources again use different numbers: the website says 8,000+ e-commerce sellers since 2018, the Xero listing says trusted by 10,000+ sellers and accountants. Neither states a measurement date.

## Who should not buy this

- **You ship a handful of orders a month.** At that volume a manual monthly journal takes twenty minutes and $21 a month buys you very little.
- **You don't use Xero or QuickBooks Online.** The output is a summary entry in one of those two ledgers. It isn't a bookkeeping tool on its own.
- **You need a non-English interface.** The app is English only, across every plan.
- **You sell on Amazon at any scale and want deferred revenue handled.** Budget for the add-on, whose price isn't on the listing, on top of the plan.
- **You want someone to tell you how to treat a transaction.** The team is explicit that it doesn't give tax or accounting advice. That stays with you or your accountant.

## FAQ

**How far back can it pull my Shopify history?**
90 days of settlements during the free trial, up to 24 months on a paid plan depending on the tier.

**How often does data post to Xero?**
You choose: per payout with AutoPost, a daily summary, weekly or monthly summaries, or manual posting. Per-payout is the most accurate for bank matching.

**I sell standard, reduced and zero-rated goods. Can it cope?**
Yes. Product Groups apply different tax rules to different groups of products.

**Does it work if I sell in USD, EUR and GBP?**
Yes, provided your Xero subscription includes multi-currency. Settlements post in their original currency.

**Can my accountant get in?**
Yes, additional users can be added, and firms can save mapping templates to reuse across clients.

**Which payment gateways are covered?**
Shopify Payments, PayPal, Klarna, Clearpay, Amazon Pay and the other major Shopify gateways, each synced independently.

**Xero only, or QuickBooks too?**
Both. The same payouts can post to QuickBooks Online instead.

## Picking your tier

Match the plan to your busiest month, not your average one, because the order cap is a hard ceiling:

- Shopify only, under 200 orders a month → **Starter 200 Lite at $21**
- One store, up to 1,000 orders → **1K Lite at $41**
- Up to 5,000 orders, or two channels → **5K Lite at $60**
- Up to 10,000 orders → **10k Lite at $100**
- Multiple marketplaces, or past 10,000 orders → check the larger bands on the pricing page, where the channel connections (up to 10) start to matter as much as the order count

Two things to confirm before you enter payment details. First, the price and tier names, because the Shopify and Xero listings currently describe different band structures and only one of them shows prices. Second, whether your Xero plan includes multi-currency, if any of your sales settle in a currency other than your home one.

👉 [Check the current tiers and pricing before you subscribe](https://linkmybooks.com/pricing?fpr=li-1b8bfa)
