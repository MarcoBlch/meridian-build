---
title: "Switching From a Subscription to One-Time Payments in Stripe: What I Changed in the Code"
published: false
description: "How I moved OutfitMaker from a monthly subscription to one-time passes in Stripe: inline price_data instead of Price IDs, passes that stack and re-chain on refund, an entitlement check that never lets one ending take away what the other paid for, a feature switch, and existing subscribers left untouched."
tags: stripe, saas, rails, webdev
canonical_url: https://meridianbuild.dev/blog/switch-from-subscription-to-one-time-payments-stripe/
cover_image: https://meridianbuild.dev/og/switch-from-subscription-to-one-time-payments-stripe.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/switch-from-subscription-to-one-time-payments-stripe/), my build log for the products I'm building, including [OutfitMaker](https://outfitmaker.ai).

To switch from a subscription to one-time payments in Stripe, you don't migrate anyone: you stop selling the subscription to new buyers, sell time-boxed passes through Checkout in `payment` mode, and leave existing subscribers on their plan until they leave. The code work is in three places: how prices reach Checkout, how passes add up and come back on a refund, and one function that decides who is entitled to what.

On December 8, [OutfitMaker](https://outfitmaker.ai) stopped selling its monthly and yearly subscription. New buyers now get a 1-year pass paid once, a 7-day pass, and packs bought by the unit. This post is the reasoning and the Stripe side of that change. It contains no revenue or customer numbers.

## Why I stopped selling the subscription

The short version, in the words of the commit: the subscription did not sell. The rest of the reasoning is about what the offer says. A monthly charge asks people to keep paying whether or not they open the app that month. A pass says "a year of this, once, nothing renews". The brief was to stay profitable while being aggressive on price, and a single payment you never have to remember to cancel is the simplest way to be both.

There was a second reason, from a week earlier. On December 2, I had already stopped the free trial with a card. Trials were ending in cancellations or declined cards after a lot of AI work had been done for free. Once you require payment first, a one-time pass is the easiest thing to say yes to.

What I didn't do: a lifetime offer. It was on the table, and I argued against it. It is the only offer you can never take back.

## Behind a switch, both states tested

Nothing changed on the day the code shipped. Everything sits behind one environment variable:

```ruby
YEAR_LIVE_ENV = "YEAR_PASS_LIVE"

def year_live?
  ENV[YEAR_LIVE_ENV] == "1"
end
```

Off, the site sells what it sold before. On, the offer screens sell one-time payments only. The terms of service had to describe the new pass before it could be sold, so the switch waited for the new version of the terms, and both states have tests. One of them renders every public page and fails if any of them still quotes the subscription price to a non-subscriber: pricing page, FAQ and its structured data, landing answers, emails, even the in-app assistant's knowledge base. Static files written by hand (comparisons, `llms.txt`) were rewritten for the new state.

The same day, a rake task rewrote 86 sentences in 43 blog posts that still quoted the old prices. Each sentence had to be found exactly once in production before anything was written.

## Inline price_data instead of Stripe Price IDs

The subscription used Stripe Prices with `currency_options`: one Price, an amount per currency. The packs used the same thing. For one-time payments, I dropped Price IDs entirely and build the price inline from one grid in the code:

```ruby
year_pass: { "EUR" => 1999, "USD" => 1999, "GBP" => 1999 },
week_pass: { "EUR" => 199, "USD" => 199, "GBP" => 199 },
lp_pack3:  { "EUR" => 199, "USD" => 199, "GBP" => 199 },
```

```ruby
line_items: [{ quantity: 1,
               price_data: { currency: currency.downcase,
                             unit_amount: PriceBook.amount(:year_pass, currency),
                             product_data: { name: ... } } }]
```

The reason is a bug I would otherwise have shipped. The same decision set one figure in every currency for everything sold once: 19.99 in euros, dollars and pounds. The button showed 19.99. But a hosted pack Checkout still sent a Stripe Price ID, whose GBP currency option held the old pound amount. The button and the charge would have disagreed. With `price_data`, what the page shows and what Stripe charges come from the same line of code. There is nothing in the Stripe dashboard to keep in sync.

The subscriptions keep their Price IDs and their own GBP amounts, because existing subscribers are still billed on them.

## Passes that stack, and come back on a refund

A pass is a row with an end date. Buying another while one runs extends it: the new pass starts when the last one ends.

```ruby
starts = [user.premium_passes.running.maximum(:ends_at), Time.current].compact.max
pass = create!(user: user, stripe_session_id: session_id, ends_at: starts + length, kind: kind.to_s, ...)
```

The grant is idempotent on the Checkout session id, because Stripe replays webhooks.

Refunds were the part review caught. Say someone buys a year, then a week, and then withdraws the year within the 14 days. If you only end the refunded pass, the week still starts on day 365, and they have nothing for a year. So revoking a pass moves every later pass up by the time it frees:

```ruby
def revoke!
  return if refunded_at.present?

  transaction do
    now = Time.current
    freed = ends_at - [starts_at, now].max
    update!(refunded_at: now)
    if freed.positive?
      user.premium_passes.where(refunded_at: nil).where("ends_at > ?", ends_at).find_each do |later|
        later.update!(ends_at: later.ends_at - freed)
      end
    end
  end
  self.class.downgrade_if_unentitled(user)
end
```

A partial refund on a pass payment also revokes the pass. There is no half of a pass.

## One function decides who is entitled

During the transition, the same person can hold a pass and an old subscription, in any state Stripe can produce: active, trialing, past due, cancelled at period end. The bug to avoid is one of them ending and taking away what the other paid for.

So every path that ends something (a pass expiring or refunded, a subscription cancelled, deleted, or failing its retries) goes through one function:

```ruby
def downgrade_if_unentitled(user)
  return unless user.subscription_tier == "premium"
  return if user.premium_passes.running.exists?
  return if %w[active trialing].include?(user.subscription&.status.to_s)

  user.update!(subscription_tier: "free")
end
```

Before this, a failed renewal of an old subscription would have downgraded someone with a running pass. Now nothing downgrades a user directly.

## What stays for existing subscribers

Everything. The plans page, the customer portal, cancellation, webhooks and emails are untouched for anyone who has a subscription. Old links that said `plan=premium` land on the offers page instead of a subscription Checkout. A subscriber who cancels later can buy a pass like anyone else.

One more detail: what a pass includes is written on the pass when it is sold, and never recomputed. The 7-day pass used to include monthly image previews; new ones don't, since previews are now sold in packs. A 7-day pass bought before the switch keeps its previews until it ends, whatever was bought since.

## What I'd keep from this

- Don't migrate subscribers. Stop selling, and let the old plan live until it ends.
- Put the change behind a switch, and test both states, including every page that quotes a price.
- For one-time payments, build prices inline from one grid. A Price ID is one more place for amounts to disagree.
- Passes stack. When one is refunded, move the later ones up.
- Funnel every "entitlement ended" event through one function that checks everything the user still holds.
- Record what a purchase includes at the time of sale.

The currency side of this grid has its own story in [the Black Friday dry run that billed Americans in euros](https://meridianbuild.dev/blog/black-friday-dry-run-americans-billed-in-euros/). The same one-time payment and passes are the base of the [gift box I sold for Christmas](https://meridianbuild.dev/blog/sell-a-gift-of-your-app-with-stripe-checkout/). And for why I check what the payment screens promise against what the code does, see [payment screens that promised what the code did not do](https://meridianbuild.dev/blog/payment-screens-promised-what-the-code-did-not-do/).

## FAQ

**Can I switch from a subscription to one-time payments in Stripe without migrating customers?**
Yes. Stop offering the subscription in your Checkout flows, sell one-time payments in `payment` mode, and keep handling existing subscriptions' webhooks until they end.

**Should I use Stripe Price IDs or price_data for one-time payments?**
For a small set of one-time products priced from your own grid, inline `price_data` keeps the shown price and the charged price in one place. Price IDs make sense when the price is managed in Stripe.

**How do I handle a refund when a customer has several prepaid periods?**
End the refunded period now, and shift every later period earlier by the time it freed, so the customer keeps what they still paid for.
