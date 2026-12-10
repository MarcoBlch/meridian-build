---
title: "Seasonal SEO Two Weeks Before Christmas: Refresh the Old Pages Instead of Writing New Ones"
description: "Two weeks before Christmas, a new page has no time to get indexed and climb. Refreshing the seasonal posts you already have, keeping their URL, rewriting them around the query people type, and linking to them from pages with traffic is faster. How I did it for five Christmas and New Year's Eve posts on OutfitMaker, and what Search Console showed a week later."
pubDate: 2026-12-21
tags: [growth, seo, rails]
project: outfitmaker
draft: true
---

Two weeks before a seasonal peak, refresh the pages you already have instead of writing new ones. An existing URL is already indexed, sometimes already on page one for long queries, and a rewrite around the exact query people type only has to be recrawled. A new URL has to be discovered, crawled, indexed and trusted first, and the season is over before that happens.

That was the situation on [OutfitMaker](https://outfitmaker.ai) on December 10. Five seasonal posts, Christmas and New Year's Eve outfits in English, French and Spanish, already published and almost invisible in Google. This post is the method I used to refresh them, and what Search Console said a week later.

## The pages existed, Google barely showed them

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

The other direction: the five posts carry one line to the Christmas [gift box](/blog/sell-a-gift-of-your-app-with-stripe-checkout/) while its campaign runs. Never the other way round: the gift page sells and doesn't send people away.

Last step: request indexing for the five URLs in Search Console, and send them to IndexNow.

## RÉSULTATS À REMPLIR LE 18/12

<!--
À remplir après la mesure GSC du 18/12 (et remesure du 02/01 en mise à jour éventuelle).
Pour chacun des 5 articles, même fenêtre que le tableau du début (28 jours) ET la semaine depuis le rafraîchissement :
- impressions, clics, position moyenne ;
- requêtes nouvelles sur la requête courte (« what to wear for christmas », « what to wear on new year's eve », « quelle tenue pour noël », « qué ponerse en navidad ») ;
- date de déploiement réelle du rafraîchissement (branche blog-xmas-refresh-dec11, pas encore en prod le 11/12) et date de la demande d'indexation.
Ne rien écrire ici sans le chiffre GSC. Si rien n'a bougé, le dire tel quel.
-->

## What I'd keep from this

- Two weeks before a peak, refresh what is indexed. Create new pages in the off season, when they have time.
- Never move the URL. If your framework rewrites slugs from titles, write around the callback.
- Put the exact query in the title, H1, meta and first sentence, and answer it in two sentences.
- Refuse to overwrite a page that changed since you read it.
- Link from the pages that already have traffic, and give seasonal links an end date in code.

The same "links from where the traffic is" idea is in [internal links on four sites with four stacks](/blog/internal-links-four-sites-four-stacks/), and the wider list of what worked for me in search is in [SEO for indie hackers: what actually worked](/blog/seo-for-indie-hackers-what-actually-worked/).

## FAQ

**Should I update an old post or write a new one for a seasonal keyword?**
Close to the season, update the old one: it is already indexed and has history. Write new seasonal pages months ahead, so they have time to be crawled and to collect links before the peak.

**Does changing the title of a post change its URL?**
In many CMSs and Rails apps using FriendlyID, yes, if the slug is generated from the title on save. Check before you edit, and write the new title without triggering slug regeneration.

**Should I change the publish date when I refresh a post?**
I keep the original publish date and update the modified date, which feeds `dateModified` and the sitemap `lastmod`.
