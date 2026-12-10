---
title: "Where Do Replies to Your Transactional Emails Go? Two Addresses on My Site Did Not Exist"
published: false
description: "Our emails were delivered fine, but replies to them went nowhere: the invitation emails used contact@ as sender and Reply-To, the privacy policy listed privacy@, and neither mailbox existed. How I audited every email address in the code of a small SaaS, what each one does, and the two-minute fix."
tags: email, webdev, supabase, saas
canonical_url: https://meridianbuild.dev/blog/where-do-replies-to-transactional-emails-go/
cover_image: https://meridianbuild.dev/og/where-do-replies-to-transactional-emails-go.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/where-do-replies-to-transactional-emails-go/), my build log for [FastPass](https://fastpass.email), a paid inbox where people pay to reach you and get refunded if you don't reply.

Replies to a transactional email go to its `Reply-To` header if it has one, otherwise to its `From` address. If that mailbox doesn't exist on your mail host, the reply bounces or disappears, and nothing in your sending dashboard will tell you, because sending worked. That was the case for two addresses on [FastPass](https://fastpass.email): the emails went out, and the answers went nowhere.

I found it by accident, while drafting a short email to someone who had just joined, and wondering which address they would most likely reply to. This post is the audit I did after that, and why "the emails are delivered" is only half of the question.

## The email said "just reply"

FastPass sends invitation codes by email. The template ends with:

```text
Any question, just reply to this email.
```

The send call, in a Supabase edge function, through Postmark:

```ts
body: JSON.stringify({
  From: 'FastPass <contact@fastpass.email>',
  To: request.email,
  ReplyTo: 'contact@fastpass.email',
  Subject: INVITATION_EMAIL_SUBJECT,
  HtmlBody: htmlContent,
  TextBody: textContent,
  MessageStream: 'outbound',
})
```

Postmark was happy with this. The domain is verified for sending, so any address at it can be a sender. But sending and receiving are two different systems. Sending goes through Postmark. Receiving goes through the MX records of the domain, which point to a regular mail host, and on that host there were exactly two mailboxes: `info@` and one other. No `contact@`.

So every reply to an invitation, from the people most likely to have a question, was going to an address that did not exist.

## How to audit every email address on a site

The steps, in the order I'd do them again:

**1. List every address the code can show or send from.** One grep over the front end and the server functions:

```bash
git grep -n -E "[a-z0-9.+-]+@fastpass\.email|@resend\.dev|ReplyTo|reply_to" src supabase
```

Then the same for templates and translation files, because addresses hide in copy too. Ours was in the i18n files: "Your code will come by email from contact@fastpass.email."

**2. For each one, write down its role.** An address can be a sender, a Reply-To, a `mailto:` link on a page, a line in a legal text, or a contact point in structured data. Each role has a different failure.

**3. For each one, check that something receives it.** That means the mail host's list of mailboxes and forwards, not the sending provider. Sending providers know nothing about your inbox.

**4. For each mailbox that exists, check where it forwards.** That one surprised me too, see below.

Here is what came out:

| Address | Where it is used | Receives mail? |
|---|---|---|
| `contact@` | From and Reply-To of invitation codes and directory invitations; named in the invitation request popup (EN and FR) | No |
| `privacy@` | Privacy policy (4 links) and terms (2) | No |
| `info@` | Footer, home page structured data, terms, privacy | Yes |
| `noreply@` | From of paid messages and reminders | Not meant to: their Reply-To is a per-message address |
| `noreply@resend.dev` | From of the refund and timeout notifications | Not ours |

## The privacy address was worse than the contact one

A lost reply to an invitation is a missed conversation. A lost email to `privacy@` is a data request that nobody reads, from someone exercising a legal right, at the exact address the privacy policy tells them to use. The policy was correct, the law was respected on paper, and the mailbox did not exist.

This is the same class of bug as [a privacy policy URL nobody was watching](https://meridianbuild.dev/blog/privacy-policy-url-nobody-was-watching/) on another product: the legal page is written once, then never tested like a feature.

## The design that already worked: one address per message

Not everything was broken. The paid messages, the core of FastPass, already do replies properly:

```ts
From: 'FastPass <noreply@fastpass.email>',
ReplyTo: `reply+${messageId}@reply.fastpass.email`,
```

The Reply-To is a per-message address on a subdomain whose MX points to Postmark's inbound service. When the receiver replies, Postmark parses the email and calls a webhook with the message id taken from the address. That is how a reply becomes part of a conversation instead of landing in a shared inbox.

So the product's main path was fine, and the two broken addresses were on the edges: invitations and legal pages. That's typical. The core flow gets tested every day. The edges get written once.

## Two more things the audit found

**A sandbox sender.** Two older notification functions, refund and timeout, still send from `noreply@resend.dev`, the shared test sender of another email provider, and one of them says "Questions? Reply to this email". Whether those functions actually send in production depends on a secret being configured, which you can't see from the code. Either way, a reply to them would never reach us. They are on the list to move to the same setup as the paid messages.

**A forward to a dead address.** `info@` itself forwarded to two inboxes. One of them was an old address that now rejects mail ("Mail delivery failed"). Every email to `info@` was delivered once and bounced once. Harmless for us, confusing for whoever reads the bounce first.

## The fix: two forwards, no code

The fix doesn't need a deploy. On the mail host, create `contact@` and `privacy@` as forwards to `info@`. Two minutes. And because a reply is routed when it is sent, not when the original email was sent, it also fixes replies to every invitation that already went out.

I prefer that to changing the code to use `info@` everywhere, for one reason: emails that already went out carry `contact@` forever. Only the receiving side can fix those.

After that, the check that matters is not "is the forward configured" but "does a test email arrive". Send one to each address from an outside account, and read it where you actually read email.

## What I'd keep from this

- "Delivered" is a sending metric. Replies are a receiving problem, owned by your MX records, not your email API.
- Grep for every address in code, templates, translations and legal pages, and give each one a role.
- Every address you show must receive mail, and every forward must land somewhere that accepts it.
- For replies that belong to a conversation, use a per-message Reply-To on an inbound-parsing subdomain.
- Fix on the receiving side when emails already went out with the wrong address.
- Test by sending real mail to each address, not by reading config.

If you're setting up sending on a subdomain, [the Mailgun "domain not found" error I hit](https://meridianbuild.dev/blog/mailgun-sending-subdomain-domain-not-found/) is the sending side of the same split. And for the other half of "the email API said OK", see [Supabase generateLink does not send email](https://meridianbuild.dev/blog/supabase-generatelink-does-not-send-email/).

## FAQ

**Where does a reply to a transactional email go?**
To the `Reply-To` address if the email has one, otherwise to the `From` address. Your mail host (MX records) must accept mail for that address.

**Does a verified sending domain mean the address can receive mail?**
No. Verification lets a provider send as any address on the domain. Receiving depends on the mailboxes and forwards on the host your MX records point to.

**How do I fix replies to emails that were already sent?**
Create the missing mailbox or a forward with the exact address used. Replies are routed when they are sent, so old emails start working immediately.
