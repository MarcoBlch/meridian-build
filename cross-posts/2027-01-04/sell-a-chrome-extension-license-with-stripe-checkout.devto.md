---
title: "How to Sell a Chrome Extension License With Stripe Checkout: One Payment, a Key Shown Once, a Price That Climbs"
published: false
description: "To sell a paid Chrome extension without a subscription, create a Stripe Checkout session in payment mode on your server, create the license on the webhook, show the key once, store only its hash, and revoke it on refund. How I built that for a GEO extension on Cloudflare Workers, with a price ladder that goes up as licenses sell."
tags: stripe, chrome, cloudflare, saas
canonical_url: https://meridianbuild.dev/blog/sell-a-chrome-extension-license-with-stripe-checkout/
cover_image: https://meridianbuild.dev/og/sell-a-chrome-extension-license-with-stripe-checkout.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/sell-a-chrome-extension-license-with-stripe-checkout/), my build log for the products I'm building, including [citedinstead](https://citedinstead.com).

To sell a Chrome extension license with Stripe Checkout, keep everything on your server: create a one-time Checkout session there, create the license when the webhook says the payment succeeded, show the license key exactly once on the page the buyer lands on, store only a hash of it, and revoke it when the payment is refunded. The extension itself never talks to Stripe. It only sends the key with each request.

This is how I'm selling the Chrome extension of [citedinstead](https://citedinstead.com), which asks AI assistants who they recommend instead of the site you're on. I've already written about [who pays for the AI calls](https://meridianbuild.dev/blog/bring-your-own-key-except-the-first-check/): one check on my keys, then the customer's own keys. This post is the other half: the price and the license.

## Why a license and not a subscription

Once customers bring their own API keys, my cost per user after the first check is close to zero: a Worker request and a few database rows. A monthly fee would mostly charge people for the AI calls they already pay for directly. So the offer is one payment, no renewal, and the Checkout line says it in those words:

```ts
"line_items[0][price_data][product_data][description]":
  "One payment, no subscription. Includes one check on our keys, then checks on your own API keys.",
```

And no free trial. A license includes one check on my keys, and that check is sized by the price paid. A trial without payment is a check I pay for, for anyone who installs the extension.

## A price ladder that climbs as licenses sell

The price is not fixed. It goes up in steps as licenses sell, from a configuration string:

```ts
/** "price:until" steps: $10 while fewer than 50 licenses are sold, $19 below 100, $29 below 150, then $39. */
export const EXT_PRICE_LADDER_DEFAULT = "10:50,19:100,29:150,39";

export function priceForExtSale(sold: number, ladder: LadderStep[]): number {
  for (const s of ladder) if (s.until == null || sold < s.until) return s.price;
  return ladder[ladder.length - 1].price;
}
```

The early buyers get the lowest price, and the page can say honestly that it will go up, because the code makes it go up. The ladder is an environment variable, so changing it is a config change, not a deploy. If the string is malformed, the parser falls back to the default instead of selling at a broken price.

Two choices in the count that I'd make again:

```ts
/** Licenses sold through Stripe so far (hand-made licenses do not count; refunded ones do). */
export async function extSalesCount(db: D1Database): Promise<number> {
  const r = await db.prepare("select count(*) as n from ext_licenses where session_hash is not null").first<{ n: number }>();
  return Number(r?.n || 0);
}
```

Licenses I create by hand (for the Chrome Web Store reviewer, a replacement, a gift) don't move the price. Refunded ones do: otherwise buying and refunding would be a way to keep a step open.

The price paid is stored on the license, and it decides the size of the included check: 3 questions to 3 assistants below $29, 5 questions to every assistant from $29. The buyer who paid $10 and the one who paid $39 both get what their price promised, even after the ladder moved.

## Creating the Checkout session without the Stripe SDK

The server runs on Cloudflare Workers, and the call is one `fetch` with form parameters. No SDK, no Stripe product to create in the dashboard:

```ts
const p = new URLSearchParams({
  mode: "payment",
  submit_type: "pay",
  "line_items[0][quantity]": "1",
  "line_items[0][price_data][currency]": "usd",
  "line_items[0][price_data][unit_amount]": String(Math.round(price * 100)),
  "line_items[0][price_data][product_data][name]": "citedinstead Chrome extension license",
  success_url: `${origin}/extension/welcome?session_id={CHECKOUT_SESSION_ID}`,
  cancel_url: `${origin}/extension#license`,
  "metadata[product]": "extension",
  "metadata[ladder_price]": String(price),
  "payment_intent_data[metadata][product]": "extension",
});
```

The secret is a restricted Stripe key with only "Checkout Sessions: write". If it isn't set, or if the Chrome Web Store URL isn't set yet, the buy button is hidden and the endpoint answers 503. You can't buy a license for an extension you can't install.

On an error, the code throws with the HTTP status only, never Stripe's response body: the logs should not depend on what a third party decides to echo back.

## The license key: random, hashed, shown once

When the webhook (or the welcome page, see below) sees a paid session, it creates the license:

- a random key: `cil_` followed by 24 random bytes in base64url;
- only its SHA-256 hash in the database;
- the price paid, the currency, the payment intent, and a hash of the Checkout session id.

The buyer still has to see the key once. So the key is also stored encrypted in a separate "reveal" row, with an AES key derived from the Checkout session id. The database never holds the session id itself, only its hash. Whoever reads the database can't decrypt the key. Whoever holds the session id, the buyer coming back from Stripe, can.

Showing it is a one-shot update:

```ts
const w = await env.DB.prepare("update ext_key_reveals set sealed=null, shown_at=? where session_hash=? and sealed is not null")
  .bind(now, sh).run();
if (w.meta.changes !== 1) return { state: "gone" };
```

Of two requests at the same moment, one gets the key and the other gets "already shown". A GET on the welcome page only says whether the key is ready. The key comes back from a POST, so a link preview or a browser prefetch can't consume it. After 24 hours, an hourly cleanup deletes the reveal row whether it was shown or not.

A lost key is not recovered, it is replaced: a new key for the same license, same price and same included check, and the old key stops working.

## When the webhook is late

The buyer lands on the welcome page right after paying, sometimes before Stripe's webhook arrives. Instead of a spinner that waits, the page asks Stripe for the session directly and runs the same fulfilment:

```ts
if (st.state === "pending") {
  const s = await fetchSession(c.env, sid);
  if (s && isExtensionSession(s) && s.id === sid) {
    await fulfillExtension(c.env, s);
    st = await revealLicense(c.env, sid, false);
  }
}
```

Fulfilment is idempotent on the session: an `insert or ignore` keyed on the session hash, in one batch with the reveal row, so the webhook and the page can both run it and only one license exists.

## Refunds revoke the license

`charge.refunded` arrives with a payment intent. If it matches a license, the license is revoked, and every check with that key stops working:

```ts
await env.DB.prepare("update ext_licenses set status='revoked' where payment_intent=? and status='active'")
  .bind(paymentIntent).run();
```

That's why the payment intent carries `metadata[product] = "extension"` too, and why the license stores it. The same webhook also handles other products. A refund that matches nothing is not ignored: it leaves a trace for a human to look at.

## What I'd keep from this

- If customers pay for their own usage, sell a license, not a subscription.
- A price ladder in config lets early buyers pay less, honestly. Count refunds, not hand-made licenses.
- Store the price paid on the license, and let it decide what the license includes.
- Store a hash of the key. Show the key once, from a POST, with a one-shot update.
- Let the return page fulfil from Stripe if the webhook is late, with the same idempotent code.
- Revoke on refund through the payment intent, and keep a trace of refunds you can't match.

At the time of writing, the extension is waiting for its Chrome Web Store listing, and the buy button stays hidden until it's there. If you want the background on why checking AI recommendations matters at all, it started with [how I got ChatGPT to recommend my product](https://meridianbuild.dev/blog/how-i-got-chatgpt-to-recommend-my-product/).

## FAQ

**How do I sell a paid Chrome extension without a subscription?**
Use Stripe Checkout in `payment` mode from your own server, create a license key on the `checkout.session.completed` webhook, show it once to the buyer, and have the extension send it with each request to your API.

**Where should a Chrome extension store a license key?**
In `chrome.storage.local`, not in `localStorage` or synced storage. On the server, store only a hash of the key.

**What happens to the license if the customer gets a refund?**
Match the refund's payment intent to the license and revoke it, so the key stops working on the next request.
