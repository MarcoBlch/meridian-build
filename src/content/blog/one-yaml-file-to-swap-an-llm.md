---
title: "One YAML File to Swap an LLM. The Model ID Was Not the Only Thing That Changed."
description: "In April I moved every Gemini model ID in OutfitMaker into config/gemini.yml so a model migration would be one environment variable. In September the migration came, and the new models lived on a different Vertex host. What the file got right, what it missed, how it grew to 14 keys, and the one call site that still builds the old URL."
pubDate: 2026-12-10
tags: [rails, ai, architecture]
project: outfitmaker
---

[OutfitMaker](https://outfitmaker.ai) calls Gemini for almost everything: reading a photo of a garment, suggesting outfits, rendering a look, writing the capsule plan people pay for. In April, the model IDs for all of that were string literals spread across six service files.

That month I made one file the single place where models are named. In September, the migration it was built for actually happened. This post is about what the file got right, the one thing it couldn't cover, and what it has become since.

## April: one file, four keys

Commit c1625c4, April 9. The commit message is a promise:

> When Gemini 3 GA drops, migration is a single Railway env var change instead of a multi-file code edit.

The file was small:

```yaml
default: &default
  flash_model: <%= ENV.fetch("GEMINI_FLASH_MODEL", "gemini-2.5-flash") %>
  image_model: <%= ENV.fetch("GEMINI_IMAGE_MODEL", "gemini-2.5-flash-image") %>
  text_embedding_model: <%= ENV.fetch("GEMINI_TEXT_EMBEDDING_MODEL", "text-embedding-004") %>
  multimodal_embedding_model: <%= ENV.fetch("GEMINI_MULTIMODAL_EMBEDDING_MODEL", "multimodalembedding@001") %>
```

loaded once at boot and frozen:

```ruby
GEMINI_CONFIG = Rails.application.config_for(:gemini).freeze
```

Each service then built its own Vertex URL with `GEMINI_CONFIG[:flash_model]` in it. In June, one more literal turned up in a rake task, and the comment written next to the fix repeats the promise: "a Gemini-version migration is a GEMINI_FLASH_MODEL env flip on Railway, not a code edit."

## September: the env flip that would have broken everything

The migration came on September 15, commit 731f3ad. Google was retiring the 2.5 models: the image model in early October, the text model a couple of weeks later. The new defaults were `gemini-3.5-flash-lite` for text and `gemini-3.1-flash-lite-image` for images.

If I had only flipped the env var, every call would have failed. The Gemini 3.x models are served from the Vertex `global` location only, and the global host is not built like the regional ones. The services were building this:

```ruby
@location = ENV["GOOGLE_CLOUD_LOCATION"] || "us-central1"
@api_endpoint = "https://#{@location}-aiplatform.googleapis.com/v1/projects/#{@project_id}/locations/#{@location}/publishers/google/models/#{GEMINI_CONFIG[:flash_model]}:generateContent"
```

With `global`, there is no `global-aiplatform.googleapis.com`. The host drops the region prefix, and the regional hosts answer 404 for 3.x models. So the model name was in one file, but the knowledge of where that model lives was copied into four services.

The fix was to give the URL the same treatment the model name got. One module builds it:

```ruby
module GeminiVertex
  def self.flash_generate_content_endpoint(project_id, location: GEMINI_CONFIG[:vertex_flash_location], model: GEMINI_CONFIG[:flash_model])
    host = location == "global" ? "aiplatform.googleapis.com" : "#{location}-aiplatform.googleapis.com"
    "https://#{host}/v1/projects/#{project_id}/locations/#{location}/publishers/google/models/#{model}:generateContent"
  end
end
```

with a new key in the file, `vertex_flash_location`, defaulting to `global`, and three tests: global drops the prefix, a regional location keeps it, and the defaults come from the config. The four services went from two lines each to one call.

Two details I'd do the same way again. The embeddings did not move: they stay regional on `GOOGLE_CLOUD_LOCATION`, and the file says so in a comment. And I changed the defaults in the YAML instead of setting env vars on Railway. The env vars are there for an emergency switch. The normal change goes through git, where the tests see it and the history explains it.

## What the file turned into

The file kept growing after the migration, and every addition was the same kind of thing: a decision about which model, or how to call it, that would otherwise sit inside a service.

**A model per language.** The capsule plan is a paid document written in English, French or Spanish. On November 16, on sample profiles, the lite model wrote 2 valid French plans out of 4: missing accents, missing pieces. `gemini-3.5-flash` wrote 4 out of 4. So French got its own key, and the choice is a fallback chain:

```ruby
def self.model_for(locale, config = GEMINI_CONFIG)
  config[:"capsule_model_#{locale}"].presence || config[:capsule_model].presence || config[:flash_model]
end
```

English and Spanish have empty keys, so nothing changed for them. Switching to the stronger model brought its own surprise: it thinks before it answers, the thinking counts against the output limit, and at 8,192 tokens every answer came back cut in the middle of the JSON. The limit is now 32,768, with a comment that says why.

**Which API carries a call.** A hidden prototype that renders outfits on a photo of the person uses two models, and a key, `relooking_api`, decides whether they go through Vertex or through the Generative Language API with a plain key. Vertex is the default because photos of people go through Vertex only. Both models were checked on that path on November 17 before it became the default.

**How a photo is read.** `photo_media_resolution`, added November 22, sets the resolution Gemini reads garment photos at. That one has [its own post](/blog/shrinking-photos-did-not-cut-my-gemini-bill/).

**A parameter nobody has tried yet.** `capsule_worn_aspect_ratio`, added December 4, is empty by default, and the comment says why: "the parameter has not been tried against the API yet." An empty key that documents an untested option is better than a guess hardcoded in a job.

The file now has 14 keys, and `GEMINI_CONFIG[...]` appears on 15 lines across 9 files. There are no Gemini model IDs left as string literals in the app's code.

## The call site that still builds the old URL

I grepped for the regional URL pattern before writing this. Two places still build it.

The embedding service, on purpose: embeddings stay regional.

And the rake task from June, the one whose comment promises that a migration is "an env flip". It still builds `"https://#{location}-aiplatform.googleapis.com/..."` with the flash model in it. The September commit fixed the four services and missed this task. With a 3.x model on a regional host, it should fail the same way the services would have. I haven't run it since September, which is probably why nothing told me. It is a seeding task, not a request path, but the fix is one line, and it is on my list.

There are also two comments in the services that still talk about `gemini-2.5-flash`. Harmless, but they are the kind of thing that sends the next reader down the wrong path.

## What I'd keep from this

- Centralizing model IDs is worth it, but a model generation can change more than the ID: the location, the host, the API, the output limit. Put those in the same file.
- Build the endpoint in one place, and test it.
- Next to every default, write why it is the default, with the date and the sample that decided it. "2 out of 4 vs 4 out of 4, November 16" is worth more than the key name.
- Keep the env override for emergencies, change defaults in git.
- After a migration, grep for the old shape of the URL, not only the old model name. That is how I found the rake task, three months late.

This is the same habit as the [circuit breakers I patched into a gem](/blog/circuit-breakers-in-production-rails-patching-the-gem/): the AI provider is a dependency that changes under you, so everything about how you reach it should live where you can see it.
