---
title: "Active Storage Variants Keep the Original Filename: How My Sample Data Grew to 6 Million Rows"
published: false
description: "Active Storage variant blobs keep the base filename of their source, so any lookup of blobs by filename also returns the variants. In OutfitMaker, a sample wardrobe built from blobs found by name picked up its own WebP thumbnails as new sample pieces, each new wardrobe was bigger than the last, and the Postgres volume reached 87 percent. The query that excludes variants, and the guard I added."
tags: rails, ruby, postgres, webdev
canonical_url: https://meridianbuild.dev/blog/active-storage-variants-keep-the-original-filename/
cover_image: https://meridianbuild.dev/og/active-storage-variants-keep-the-original-filename.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/active-storage-variants-keep-the-original-filename/), my build log for the products I'm building, including [OutfitMaker](https://outfitmaker.ai).

Active Storage variant blobs keep the base filename of their source: a variant of `sample_top.jpg` is a blob named `sample_top.jpg` or `sample_top.webp`. So any query that finds blobs by filename also finds their variants. If you look up blobs by name, exclude the ones attached to an `ActiveStorage::VariantRecord`, and put a ceiling on how many results you accept.

I learned that on December 7, when the Postgres volume of [OutfitMaker](https://outfitmaker.ai) reached 87 percent. A table that should have grown by a few dozen rows per signup had about 6 million rows. This post is how a performance fix for thumbnails turned into a loop that fed itself, and the query that closed it.

## The feature: a sample wardrobe for new accounts

A new account starts with an empty wardrobe, which is a bad first screen for an app that suggests outfits from your clothes. So new users can start with a sample wardrobe: a few dozen real garment photos, shared by every sample wardrobe, each with a background-removed cutout.

The service doesn't keep a list of those photos. It finds them by naming convention:

```ruby
#   sample_{gender}_{clothing_type}_{color}_{category}.jpg
#   sample_{gender}_{clothing_type}_{color}_{category}_nobg.png  (bg-removed)
# We parse the filename to derive metadata at runtime.

def find_blobs(gender)
  # Only originals (.jpg), not cleaned versions (_nobg.png)
  ActiveStorage::Blob
    .where("filename LIKE ? AND filename NOT LIKE ?", "sample_#{gender}_%", "%_nobg.png")
    .order(:filename)
    .to_a
end
```

Every blob whose name starts with `sample_` is a sample piece, and its metadata (type, color, category) is read from the name. Until December this was fine, because the only blobs with those names were the ones I had uploaded.

## The change: WebP thumbnails

On December 1, the wardrobe page weighed 22.8 MB on mobile for 29 pieces: every photo was served at its original size. The fix was the textbook one, Active Storage variants:

```ruby
IMAGE_VARIANTS = {
  thumb: { format: "webp", resize_to_limit: [400, 800], saver: { quality: 80 } },
  medium: { format: "webp", resize_to_limit: [900, 1800], saver: { quality: 80 } }
}.freeze

has_one_attached :image do |attachable|
  IMAGE_VARIANTS.each { |name, options| attachable.variant name, **options, preprocessed: PREPROCESS_IMAGE_VARIANTS }
end
```

New uploads got their variants right away. For the existing photos, a hand-started backfill job went through them in batches, with a stop switch.

Then the backfill reached the sample photos.

## How the loop worked

A variant is stored as a new blob, attached to an `ActiveStorage::VariantRecord`. And that new blob is named after its source: same base name, new extension. So after the backfill, the database held, for each sample photo:

- `sample_neutral_top_white_tshirt.jpg`, the original;
- variant blobs whose names also started with `sample_neutral_top_white_tshirt`.

The lookup `filename LIKE 'sample_neutral_%'` matched all of them. So the next sample wardrobe handed out the variants as sample pieces too. Those pieces got variants of their own from the backfill. The next sample wardrobe picked up those as well. Every new sample wardrobe was bigger than the one before, and nothing in the code put a limit on "a few dozen".

There was a second, smaller bug in the same area that made it worse. Active Storage finds an existing variant again by a digest of its options hash. The hash that comes back from a thumbnail URL is JSON, with `format` as a string. Mine had `format: :webp` as a symbol. Different digest, so the first visit of each thumbnail URL made the same variant a second time. The fix is a comment and one character:

```ruby
# Keep `format` first and as a string: a variant is found again by the
# digest of this hash, and the hash that comes back from a thumbnail URL
# (JSON) has its format first and as a string. With a symbol, the first
# visit of each thumbnail URL made the variant a second time.
```

## How to exclude variant blobs from a filename lookup

The fix, commit d9375af, is a condition on the blob: only blobs that are not themselves the file of a variant record count as sample sources.

```ruby
ORIGINAL_BLOBS = <<~SQL.squish
  NOT EXISTS (
    SELECT 1 FROM active_storage_attachments variant_files
    WHERE variant_files.blob_id = active_storage_blobs.id
      AND variant_files.record_type = 'ActiveStorage::VariantRecord'
  )
SQL

def find_blobs(gender)
  ActiveStorage::Blob
    .where("filename LIKE ? AND filename NOT LIKE ?", "sample_#{gender}_%.jpg", "%_nobg.png")
    .where(ORIGINAL_BLOBS)
    .order(:filename)
    .to_a
    .uniq { |blob| blob.filename.to_s }
end
```

Three layers, on purpose:

1. **`NOT EXISTS` on variant attachments.** A variant's file is attached to a `VariantRecord`. An original never is. This is the real fix, and it doesn't depend on names.
2. **The extension in the pattern.** Originals are `.jpg`. The WebP variants no longer match at all.
3. **`uniq` by filename.** If two blobs ever share a name, only one becomes a piece.

The same condition applies to the lookup of cutouts.

## A ceiling on "a few dozen"

The deeper problem was that the service trusted the size of its query. A sample wardrobe is a few dozen pieces. Anything far above that means the lookup has gone wrong, and the right move is to stop, not to insert:

```ruby
# A sample wardrobe is a few dozen pieces. Above this the blob lookup has
# gone wrong (see ORIGINAL_BLOBS) and we refuse instead of filling the table.
MAX_SAMPLE_ITEMS = 150

if blobs.size > MAX_SAMPLE_ITEMS
  Rails.logger.error("SampleWardrobeService: #{blobs.size} sample blobs for style=#{style}, refusing")
  raise Error, "Sample wardrobe is unavailable"
end
```

A new user without a sample wardrobe sees an empty wardrobe. That's a worse first screen, and a much better failure than a full disk.

Both rules have a test. One builds originals with variants named exactly like Active Storage names them, `sample_x.jpg` and `sample_x.webp`, and checks that the new wardrobe holds the originals and nothing else. The other inserts 151 sample blobs and checks that the service refuses and creates nothing.

## What was left after the fix

The fix stops the growth. It doesn't remove the millions of rows already there, and deleting that much in production is its own operation: export first, delete in batches, check the volume, and not while the thumbnail backfill can run again. The backfill stays stopped until the cleanup is done and verified.

## What I'd keep from this

- Variant blobs keep their source's base filename. Never find "your" blobs by name alone.
- Exclude variants with a `NOT EXISTS` on `active_storage_attachments` where `record_type = 'ActiveStorage::VariantRecord'`.
- Any query whose result size drives inserts needs a ceiling and a refusal above it.
- Keep variant option hashes in the same shape the URL gives back: `format` first, as a string.
- A backfill that touches shared data deserves a stop switch you can pull between two records.

This is the same family as [the four memory defenses I added against a Sidekiq OOM](https://meridianbuild.dev/blog/four-memory-defenses-against-a-sidekiq-oom/): background work that is fine on one record and harmful on a million. And the image side of the costs is in [shrinking photos did not cut my Gemini bill](https://meridianbuild.dev/blog/shrinking-photos-did-not-cut-my-gemini-bill/).

## FAQ

**Do Active Storage variants have the same filename as the original?**
Their blobs keep the base filename of the source blob, with the variant's format as extension when it changes. A `LIKE` on the filename matches both.

**How do I query only original blobs, not variants, in Active Storage?**
Exclude blobs attached to an `ActiveStorage::VariantRecord`: `NOT EXISTS (SELECT 1 FROM active_storage_attachments WHERE blob_id = active_storage_blobs.id AND record_type = 'ActiveStorage::VariantRecord')`.

**Why does Active Storage generate the same variant twice?**
Variants are found by a digest of their options. If the options in your code differ in shape from the ones decoded from the URL (a symbol instead of a string, a different key order), the digest differs and the variant is made again.
