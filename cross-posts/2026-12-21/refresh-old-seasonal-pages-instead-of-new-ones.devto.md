---
title: "Seasonal SEO Two Weeks Before Christmas: Refresh the Old Pages Instead of Writing New Ones"
published: true
description: "Two weeks before Christmas, a new page has no time to get indexed and climb. Refreshing the seasonal posts you already have, keeping their URL, rewriting them around the query people type, and linking to them from pages with traffic is faster. How I did it for five Christmas and New Year's Eve posts on OutfitMaker, and what Search Console showed a week later."
tags: seo, rails, webdev, marketing
canonical_url: https://meridianbuild.dev/blog/refresh-old-seasonal-pages-instead-of-new-ones/
cover_image: https://meridianbuild.dev/og/refresh-old-seasonal-pages-instead-of-new-ones.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/refresh-old-seasonal-pages-instead-of-new-ones/), my build log for the products I'm building, including [OutfitMaker](https://outfitmaker.ai).

Two weeks before a seasonal peak, refresh the pages you already have instead of writing new ones. An existing URL is already indexed, sometimes already on page one for long queries, and a rewrite around the exact query people type only has to be recrawled. A new URL has to be discovered, crawled, indexed and trusted first, and the season is over before that happens.

That was the situation on [OutfitMaker](https://outfitmaker.ai) on December 10. Five seasonal posts, Christmas and New Year's Eve outfits in English, French and Spanish, already published and getting impressions, a few hundred over four weeks for the biggest ones, but ranking on almost no query Search Console would show me. This post is the method I used to refresh them, and what Search Console said a week later.

## The pages existed, their queries barely showed

Search Console, the four weeks before December 8:

| Post | What Search Console showed |
|---|---|
| EN, Christmas outfit ideas | 2 impressions |
| EN, what to wear on New Year's Eve | 3 impressions, long queries at positions 4 to 9 |
| FR, what to wear on the 31st | 43 impressions and 1 click on "quelle tenue pour le réveillon du 31", position 4.8 |
| FR, Christmas outfit | long queries only |
| ES, Christmas outfit for the office dinner | "cena de empresa" queries, positions 4 to 27 |

Nothing from the previous December: the posts were too recent to have a season behind them. So the question was not "can these pages rank" (the French one already did, on a long query) but "can they rank for the short query, in time".

## Refresh or create a new page?

The argument for a new page is that you can target the head query cleanly, with a fresh slug like `what-to-wear-for-christmas`. The argument against it, two weeks out, is time. A new URL on a small site starts with no internal links, no history, and a queue to get through before it is even indexed.

The refreshed page keeps everything it already has: its URL, its index entry, its few backlinks, the long queries it already ranks for. You only change what Google reads. So the rule I followed:

- Keep the URL. Always.
- Put the exact query in the title, the H1, the meta description and the first sentence.
- Keep the sections that already bring impressions. Add the occasions people search that were missing.
- Answer the question in the first two sentences, then expand.
- Add a short FAQ with the variants people type.
- Point internal links at the page from pages that already have traffic.

## How to refresh a seasonal page without moving its URL

The posts live in the production database, not in files. And the blog model rewrites its slug from the title on save (FriendlyID's `should_generate_new_friendly_id?`). So changing the title the normal way would have changed the URL, which is the one thing a refresh must never do.

The rewrite is a rake task that writes with `update_columns`, so no callback runs and the slug column is never touched:

```ruby
# No callback: FriendlyID never sees the new title, so the slug stays.
def write(post, entry, changed)
  post.update_columns(entry.attributes.slice(*changed).merge(
                        "reading_time_minutes" => [(entry.attributes["body"].split.size / 200.0).ceil, 1].max,
                        "updated_at" => Time.current
                      ))
end
```

`published_at` stays. `updated_at` moves, because it feeds "last updated", `dateModified` in the structured data, and the sitemap `lastmod`. `update_columns` also skips the callback that pings IndexNow, so a second task does that explicitly after the rewrite.

Each post's new version is one file: a YAML header with the new title, meta title, meta description, excerpt and FAQ, then the body. For the English Christmas post:

```yaml
title_before: "Christmas Outfit Ideas: 14 Looks From Clothes You Already Own"
title: "What to wear for Christmas 2026: 14 outfit ideas from clothes you already own"
meta_title: "What to wear for Christmas 2026: day, dinner, party outfits"
```

The old title and a couple of sentences from the old body are kept as sentinels. If the live post no longer has that title or those sentences, someone edited it since I read it, and the task refuses to overwrite it. The other posts still go through. The task is safe to run twice: a post that already holds the new content is left alone, `updated_at` included.

The body of each post now opens with a short answer, then a table by occasion (office party, Christmas Eve, Christmas dinner, Christmas day at home), then the existing looks. While rewriting, I also removed sentences that assumed the reader's age or gender, which the old versions did in a few places.

## Linking from the pages that have traffic

A refreshed page with no links pointing at it is still an orphan. The five posts were on page one for long queries with almost no internal links. So for a few weeks, one discreet line, "For the holidays: ... and ...", appears on:

- the home page, in English, French and Spanish;
- the English landing pages that bring the most traffic;
- a few well visited blog posts of the same language.

Each post gets several anchor wordings handed out by surface, so that no exact anchor is repeated more than three times across the site. And the line removes itself: each guide has a last day, December 25 for Christmas and January 2 for New Year's Eve.

```ruby
CHRISTMAS_LAST_DAY = Date.new(2026, 12, 25)
NEW_YEAR_LAST_DAY = Date.new(2027, 1, 2)
```

A seasonal link that stays up in February points people at a page that no longer answers their question. Dates in code are easier to trust than a reminder.

The other direction: the five posts carry one line to the Christmas [gift box](https://meridianbuild.dev/blog/sell-a-gift-of-your-app-with-stripe-checkout/) while its campaign runs. Never the other way round: the gift page sells and doesn't send people away.

Last step: request indexing for the five URLs in Search Console, and send them to IndexNow.

## What Search Console showed a week later

The rewrite went live in the night of December 10 to 11 (the posts' `dateModified` says 23:45 UTC on December 10). Search Console had final data up to December 16 when I measured, on December 18. So I compared the six days after the refresh, December 11 to 16, with the six days just before, December 5 to 10.

One thing first, about the table at the top of this post. Those numbers are the queries Search Console lists. Google hides rare queries, and on long seasonal searches most of them are rare, so the pages themselves had more: over the same four weeks, 244 impressions for the English Christmas post, 369 for the French New Year's Eve post, 494 for the Spanish one. The pages were not invisible. Their queries were.

Page by page, all queries counted:

| Post | Dec 5 to 10 | Dec 11 to 16 |
|---|---|---|
| EN, Christmas | 5 clicks, 132 impressions, position 5.5 | 2 clicks, 166 impressions, position 7.7 |
| EN, New Year's Eve | 0 clicks, 7 impressions, position 5.4 | 1 click, 60 impressions, position 7.5 |
| FR, Christmas | 12 clicks, 320 impressions, position 6.6 | 14 clicks, 518 impressions, position 6.3 |
| FR, New Year's Eve | 3 clicks, 130 impressions, position 6.5 | 11 clicks, 310 impressions, position 6.1 |
| ES, Christmas | 3 clicks, 234 impressions, position 7.7 | 7 clicks, 361 impressions, position 7.1 |
| Total | 23 clicks, 823 impressions | 35 clicks, 1,415 impressions |

Over the same two periods, the whole site went from 2,366 to 2,198 clicks and from 33,986 to 31,838 impressions. So the five posts grew while the site shrank a little.

Only the queries that contain christmas, new year, réveillon, navidad or noël: 0 clicks, 23 impressions, average position 7.8 before; 3 clicks, 33 impressions, position 8.8 after. "quelle tenue pour le réveillon du 31" went from 8 impressions at position 6.5 to 10 impressions and 2 clicks at position 4.0. "comment s'habiller pour noël 2026" appeared, 5 impressions at position 5.2. The short queries I rewrote the posts for, "what to wear for christmas", "quelle tenue pour noël" and "qué ponerse en navidad", do not show up at all yet.

What I can honestly conclude: not much, yet. The posts got more impressions and a few more clicks, but they are Christmas posts measured one week closer to Christmas, and six days of data cannot separate the refresh from the season. The English posts even lost position while gaining impressions, which looks like Google testing them on wider queries rather than ranking them higher. The head queries are still out of reach. The next measure is on January 2, once the season is over.

## What I'd keep from this

- Two weeks before a peak, refresh what is indexed. Create new pages in the off season, when they have time.
- Never move the URL. If your framework rewrites slugs from titles, write around the callback.
- Put the exact query in the title, H1, meta and first sentence, and answer it in two sentences.
- Refuse to overwrite a page that changed since you read it.
- Link from the pages that already have traffic, and give seasonal links an end date in code.

The same "links from where the traffic is" idea is in [internal links on four sites with four stacks](https://meridianbuild.dev/blog/internal-links-four-sites-four-stacks/), and the wider list of what worked for me in search is in [SEO for indie hackers: what actually worked](https://meridianbuild.dev/blog/seo-for-indie-hackers-what-actually-worked/).

## FAQ

**Should I update an old post or write a new one for a seasonal keyword?**
Close to the season, update the old one: it is already indexed and has history. Write new seasonal pages months ahead, so they have time to be crawled and to collect links before the peak.

**Does changing the title of a post change its URL?**
In many CMSs and Rails apps using FriendlyID, yes, if the slug is generated from the title on save. Check before you edit, and write the new title without triggering slug regeneration.

**Should I change the publish date when I refresh a post?**
I keep the original publish date and update the modified date, which feeds `dateModified` and the sitemap `lastmod`.
