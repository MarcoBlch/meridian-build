---
title: "How to Sell Your App as a Gift With Stripe Checkout: One Payment, One Link, the Recipient Activates It"
published: false
description: "To sell a gift of your app with Stripe Checkout, take a one-time payment with no account, create the gift on the webhook, email the giver a secret link, and let the recipient activate it on their own account under a row lock. Here is how I built the OutfitMaker Christmas gift box in Rails, and the details that took the most review."
tags: rails, stripe, ruby, saas
canonical_url: https://meridianbuild.dev/blog/sell-a-gift-of-your-app-with-stripe-checkout/
cover_image: https://meridianbuild.dev/og/sell-a-gift-of-your-app-with-stripe-checkout.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/sell-a-gift-of-your-app-with-stripe-checkout/), my build log for the products I'm building, including [OutfitMaker](https://outfitmaker.ai).

To sell your app as a gift with Stripe Checkout, you need three things: a one-time Checkout payment that does not require an account, a gift row that only the Stripe webhook can mark as paid, and a secret link that the recipient opens to activate the gift on their own account, exactly once. Everything else is about what happens when people click twice, share a browser, or ask for a refund after the gift was used.

That is what I built for [OutfitMaker](https://outfitmaker.ai) in December: a Christmas gift box. Someone pays once, gets a link, and gives it. The person who opens it gets a year of the app and a capsule wardrobe plan with outfits rendered on their own photos. This post is the build, not the sales: I'm not sharing numbers.

## Why a gift needs its own flow

OutfitMaker had just moved to one-time payments: a 1-year pass, a 7-day pass, packs. A gift sounds like "the same thing, bought by someone else". It isn't, for three reasons:

- The buyer has no account, and shouldn't need one. A gift buyer is often not a user.
- The person who gets the value is not the person who paid. So the payment and the activation are two separate events, days or weeks apart.
- A refund can arrive before or after activation, and those are different situations.

So the gift is its own table, with one timestamp per step:

```ruby
create_table :gift_boxes do |t|
  t.string :token, null: false      # opens the giver's checkout and its return page
  t.string :code, null: false       # the gift link, only revealed once paid
  t.string :giver_email, null: false
  t.string :recipient_name
  t.text :message
  t.datetime :paid_at
  t.datetime :expires_at            # 12 months after the payment
  t.datetime :delivered_at          # the giver's email, claimed once
  t.datetime :redeemed_at
  t.bigint :redeemed_by_id
  t.bigint :premium_pass_id
  t.bigint :capsule_plan_id
  t.datetime :refunded_at
  # ...
end
```

Two secrets, not one. The `token` is for the giver: it opens their checkout and the page they land on after paying. The `code` is the gift itself. It exists from the start, but it is only ever shown once the payment is confirmed.

## How to sell a gift with Stripe Checkout, step by step

**1. The form.** The gift page asks for the giver's email, and optionally the recipient's first name and a short message. Submitting it creates one unpaid row and sends the giver to a consent step, then to Stripe.

**2. The Checkout session.** It is a plain one-time payment, with the price built inline from the app's price grid, so there is no Stripe product to keep in sync:

```ruby
{
  mode: "payment",
  line_items: [{ quantity: 1,
                 price_data: { currency: currency.downcase,
                               unit_amount: PriceBook.amount(GiftBox::PRICE_KEY, currency),
                               product_data: CheckoutProduct.data(name: ..., description: ..., image: ...) } }],
  customer_email: @gift.giver_email,
  success_url: gift_box_success_url(token: @gift.token) + "?session_id={CHECKOUT_SESSION_ID}",
  cancel_url: gift_box_cancel_url(token: @gift.token),
  metadata: { gift_box: @gift.id, offer: "gift_box", source: @gift.source },
  payment_intent_data: { metadata: { gift_box: @gift.id } }
}
```

No `user_id` in the metadata, on purpose: there is no user. The gift id goes on the session and on the payment intent, because refunds and disputes arrive on the payment intent, not on the session.

**3. The webhook marks it paid, once.** Stripe replays webhooks, so fulfilment is idempotent under a row lock:

```ruby
def fulfil!(session)
  with_lock do
    next double_payment(session) if paid?

    now = Time.current
    update!(paid_at: now, expires_at: now + VALIDITY, stripe_session_id: session.id,
            payment_intent_id: session[:payment_intent].presence,
            amount_cents: session[:amount_total], charged_currency: session[:currency].to_s.upcase.presence)
    true
  end
end
```

`double_payment` handles a real edge case: the giver opens Checkout in two tabs and pays both. The second session does not overwrite the first. The gift keeps its first payment, and an alert tells a human to refund the other one.

**4. The giver gets the link by email, once.** The email is claimed with a conditional update before it is enqueued, and the claim is given back if enqueuing fails, so a replayed webhook sends it later instead of never:

```ruby
def claim_delivery!
  self.class.where(id: id, delivered_at: nil)
      .update_all(delivered_at: Time.current, updated_at: Time.current) == 1
end
```

**5. The return page.** When the giver comes back from Stripe, the webhook may not have arrived yet. The page says the payment is being confirmed and reloads itself. Once the gift is paid, and only if the `session_id` in the URL matches the gift's session (compared with `secure_compare`), the browser is redirected to a page whose URL carries no secret, and that page shows the link.

**6. Activation.** The recipient opens `/gift/:code`. A visitor is asked to sign in or create an account. A signed-in member gets an activation button.

## Activating the gift exactly once

"One gift, one account, once" is the rule that matters most, and like every rule of that shape it is a race. Two taps, two tabs, or two people who both got the link forwarded. The answer is the same row lock:

```ruby
def redeem!(user)
  with_lock do
    next :already_yours if redeemed? && !refunded? && redeemed_by_id == user.id
    next state unless redeemable?

    pass = PremiumPass.grant!(user: user, session_id: pass_reference, payment_intent_id: nil,
                              amount_cents: 0, currency: charged_currency, kind: PremiumPass::YEAR)
    update!(redeemed_at: Time.current, redeemed_by: user, premium_pass: pass)
    :activated
  end
end
```

A few choices in there are worth spelling out:

- A replay by the same account answers `:already_yours` and sends them to their next step. It is not an error.
- Anyone else gets the gift's state (`:redeemed`, `:refunded`, `:expired`), and the page says which.
- The pass created for the recipient has no payment intent of its own. The money belongs to the gift. So a refund can only reach the pass through the gift, never by looking up a pass by payment intent.
- If the recipient already has a pass running, the gifted year starts when that one ends. Passes stack.

The second half of the box, the capsule plan, is paid the first time the recipient makes one. The job that writes the plan is enqueued only after that transaction commits. Enqueued inside it, the job could run before the commit, find the plan unpaid, and stop. That one was found in review, not in production.

## Keeping the gift link through sign-up

Most recipients won't have an account. They open the link, get sent to sign up (password, email link, Google or Apple), and must land back on the gift afterwards. The obvious way to do that is a `return_to` parameter, which is also the obvious way to build an open redirect.

Instead, only the gift's code goes in the session, with the time it was opened, and the way back is rebuilt from a gift that exists:

```ruby
GIFT_RETURN_TTL = 30.minutes

def pending_gift_box_path
  kept = session.delete(GIFT_SESSION_KEY)
  return unless kept.is_a?(Hash) && kept["code"].present?

  gift = GiftBox.paid.find_by(code: kept["code"].to_s)
  return unless gift
  return if kept["at"].to_i < GIFT_RETURN_TTL.ago.to_i

  gift_box_activation_path_for(gift) if gift.redeemable?
end
```

The key is read once and ignored after 30 minutes. That rule is for shared computers: the next person to sign up on the same browser must not land on someone else's gift.

## A gift link is a secret in a URL

The gift code lives in the path, so it behaves like any secret in a URL. Every page that carries the token or the code sends:

```ruby
response.headers["X-Robots-Tag"] = "noindex, nofollow"
response.headers["Referrer-Policy"] = "same-origin"
response.headers["Cache-Control"] = "no-store"
```

`same-origin` and not `no-referrer`: with `no-referrer`, browsers post the activation form with `Origin: null`, and Rails' forgery protection refuses it. I learned that from a failing test.

Those pages also don't load the analytics script. The script records the page URL as a pageview, which would copy every gift code into the analytics database. The "gift activated" event is fired on the next page instead, which has no secret in its address. Requests to `/gift/:code` are throttled per IP, so the code can't be guessed by brute force.

## Refunds before and after activation

The gift box is refundable for 14 days, and a refund means different things depending on when it arrives:

```ruby
def take_back!(full:)
  with_lock do
    next :already if refunded?

    if redeemed?
      premium_pass&.revoke!
      close_undelivered_worn_step! if full
      update!(refunded_at: Time.current)
      next :revoked
    end
    next :partial_ignored unless full

    update!(refunded_at: Time.current)
    :cancelled
  end
end
```

Before activation, a full refund or a dispute simply cancels the code. After activation, the pass ends now, and any passes stacked after it move up so the recipient doesn't lose days they paid for themselves. A plan or images already delivered stay delivered. Images not yet generated are not generated once the money is gone.

## What I'd keep from this

- Separate the payment from the activation. They are two events, owned by two people.
- Only the webhook marks a gift paid. The return page only reads.
- Every "exactly once" step (paid, emailed, activated, refunded) gets a row lock or a conditional update. Stripe replays and people double-click.
- Treat the gift link like a password in a URL: no indexing, no cache, no referrer, no analytics, throttled.
- Never take a redirect target from the request. Keep an id in the session and rebuild the path.
- Write down what a refund does at each stage before you sell the first one.

The currency side of the price grid behind this is in the post about [the Black Friday dry run that billed Americans in euros](https://meridianbuild.dev/blog/black-friday-dry-run-americans-billed-in-euros/), and the checkout screens had their own lesson in [payment screens that promised what the code did not do](https://meridianbuild.dev/blog/payment-screens-promised-what-the-code-did-not-do/).

## FAQ

**Can someone buy a gift without creating an account?**
Yes. The giver only gives an email address. The Checkout session carries the gift id, not a user id, and the gift link is emailed to that address.

**What stops two people from activating the same gift link?**
A row lock on the gift. The first activation wins; anyone else sees that the gift was already activated.

**What happens if the gift is refunded after it was activated?**
The gifted pass ends immediately, later passes move up, and anything already delivered stays delivered.
