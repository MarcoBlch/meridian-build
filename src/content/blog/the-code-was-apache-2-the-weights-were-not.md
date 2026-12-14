---
title: "The Code Was Apache 2.0. The Weights Were Not."
description: "I spent two days tuning a text to speech model for narrated videos, including a clone of my own voice. pip said Apache 2.0, GitHub said Apache 2.0. Line 783 of the model card said the weights are non commercial because of the training data. Why I switched to Chatterbox and Kokoro, and the watermark I decided to keep."
pubDate: 2026-12-10
tags: [ai, architecture, indie-hacker]
---

I'm setting up a few narrated YouTube channels: long documentary style videos, in Spanish and in French, with a synthetic voice reading the script. No GPU, just the laptop that runs as my home server, with 4 CPU cores that are usually busy with something else.

For two days I tuned voices. Then, on December 10, I scrolled to the bottom of a model card and threw most of that work away. This post is about what I found there, and the checklist I now run before I tune anything.

## The model I liked

I tried three engines. Piper, with a Spanish voice released as CC0, was fast but had a metallic echo baked into the voice. Kokoro was dry and stable. And OmniVoice, from k2-fsa, was the most alive of the three.

OmniVoice does two things I wanted. It can design a voice from a short description ("male, middle-aged, low pitch"), and it can clone a voice from a reference of about ten seconds. I recorded my own voice reading a few sentences, and the clone was good. A speaker verification model scored it at 0.976 against my reference recording. The invented voices I used as a control scored 0.82 to 0.85.

It had real problems too, and I measured them:

- **The invented voices drifted.** I cut each clip into 5 second slices and compared every slice to the first one. The designed Spanish voice fell to 0.856 similarity: you could hear the voice change after a few seconds. Cloning it from its own first 6 seconds pulled that up to 0.926, still audible. Kokoro, on the same kind of text, stayed between 0.984 and 0.997.
- **It was slow.** On my machine, OmniVoice needed 67 times the length of the audio when the server was calm, and about 125 times when it was loaded. A 9 minute episode would take between 10 and 19 hours of CPU.

So by December 10 the plan was: OmniVoice only for my own cloned voice, Kokoro for everything invented. I had a "warm" filter chain for the clone, a fix for how it pronounced one name, and a fix for the gaps it left between sentences. Two days of work, all of it built on OmniVoice.

## Where the license was

Before shipping anything, I checked the license the way I usually do.

`pip show omnivoice`:

```
Version: 0.2.1
Home-page: https://github.com/k2-fsa/OmniVoice
License-Expression: Apache-2.0
```

The GitHub repository: Apache License 2.0, in the sidebar and in the LICENSE file. The GitHub README, 423 lines, does not contain the word "license".

Then the Hugging Face model card, where the weights live. Its metadata block at the top lists 646 language codes and no `license` field at all. The Hugging Face API returns nothing for it either. The sentence is in the text, at line 783 of a 786 line file:

> Our code is released under the Apache 2.0 License. The pre-trained model is licensed under the CC-BY-NC due to constraints from its training data (e.g., Emilia).

The code is Apache 2.0. The weights, the part that actually produces the voice, are non commercial, because of the data they were trained on.

## Why that kills it for me

These channels are meant to be monetized. That is the whole point of them. "Non commercial" on the weights covers every voice the model produces, the invented ones and the clone of my own voice alike: the clone is still the model talking.

I'm not a lawyer, and I'm not going to argue the edge cases of a license I don't control. The question I ask is simpler: if the authors read what I'm doing, would they say it is allowed? For a monetized channel, the honest answer is no. Nothing had been published yet, so the cost was two days of tuning, not a takedown.

The trap is worth naming, because I walked into it with my eyes open. For code, the license of the package is the license. For a model, there are at least three separate things: the code that runs it, the weights, and the data the weights were trained on. The data's license flows into the weights. The package metadata only describes the code.

## The switch

I looked for models where all three are clear, and I kept a copy of each model card next to the weights on disk, dated, so I know what I read and when.

**Chatterbox** (Resemble AI). Both cards I use, the multilingual model and its Spanish (Spain) finetune, have `license: mit` in their metadata, and the card text says "Licensed under MIT" about Chatterbox itself, on the page that hosts the weights. It also does voice cloning, so my own voice survived the switch. It is not fast either: on the loaded server, the first test took a bit over an hour for one minute of audio, filters included.

**Kokoro** (82 million parameters). `license: apache-2.0` in the metadata. The card says the training audio is under permissive licenses ("Apache, MIT, etc"), and lists the CC BY datasets it used with their licenses. No non commercial dataset in it. It runs through `kokoro-onnx`, which is MIT. It is the fast one: about 1.2 times the audio length on a calm machine, 3 to 5 times when the server is busy. It also does not clone anyone: every voice is a fixed style vector, which is why it does not drift.

So: Kokoro for the invented narrators, Chatterbox for my own voice.

## The watermark I'm keeping

The Chatterbox card has one more paragraph: every file it generates carries a Perth watermark from Resemble AI, "imperceptible neural watermarks that survive MP3 compression".

I wanted numbers rather than adjectives, so I ran the open source Perth watermarker on a clean clip and compared:

- the difference between the watermarked and clean audio sits about 15 dB below the voice;
- 90% of that difference is below 1 kHz, 10% between 1 and 4 kHz, nothing above;
- the detector scores 0.00 on the clean clip, 1.00 on the watermarked one, and still 1.00 after a 128 kbps MP3 encode.

I haven't decided yet whether I can hear it. Whichever way that goes, it stays on. A channel narrated by a synthetic voice should be detectable as one, and the watermark costs me nothing I care about.

## The checklist

What I run now, before tuning anything:

- Read the model card to the end. The license line was 3 lines from the bottom.
- Check the `license` field in the card's metadata. If it is missing, treat that as a warning, not as a default to the code's license.
- Treat pip, npm and GitHub licenses as the license of the code only.
- Look for the training data. If a dataset is non commercial, assume the weights are too until the authors say otherwise.
- Save a dated copy of every card you rely on, next to the weights.
- Decide the license question first. Tuning is the expensive part, and it was the part I threw away.

I've written before about [choosing infrastructure that can be swapped](/blog/fashn-to-gemini-vertex-ai-cant-return-images/) when a provider stops fitting. A voice model is the same kind of dependency, with one more thing to read: not only what it can do, but what you are allowed to do with what it makes.

Also worth reading: [One YAML File to Swap an LLM. The Model ID Was Not the Only Thing That Changed.](/blog/one-yaml-file-to-swap-an-llm/) and [I Drove an Old Android Phone From My Server. WhatsApp's Sign Up Screen Said No.](/blog/driving-an-old-android-phone-from-my-server-with-adb/).
