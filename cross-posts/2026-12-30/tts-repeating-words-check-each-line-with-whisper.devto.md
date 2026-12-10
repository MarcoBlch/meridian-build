---
title: "Text-to-Speech Repeating or Skipping Words? Check Every Line With Whisper and Regenerate It"
published: false
description: "Voice cloning models like Chatterbox sometimes repeat a word or swallow one. The fix that worked for me: generate one line at a time, transcribe each line with whisper.cpp, score it against the script with a penalty for repeated words, and regenerate with another seed below a threshold. The code, the scoring rules, and what whisper cannot catch."
tags: ai, python, machinelearning, opensource
canonical_url: https://meridianbuild.dev/blog/tts-repeating-words-check-each-line-with-whisper/
cover_image: https://meridianbuild.dev/og/tts-repeating-words-check-each-line-with-whisper.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/tts-repeating-words-check-each-line-with-whisper/), my build log for the products I'm building.

When a text-to-speech model repeats or skips words, don't listen to the whole file to find them: generate one line at a time, transcribe each line with whisper, compare the transcript to the script, and regenerate the line with another seed when the score is too low. With three attempts per line and a simple repetition penalty, a narration comes out with every line checked before anyone listens to it.

I use this for the narration of video episodes, with Chatterbox, an open voice model (MIT, code and weights) that can clone a voice from a few seconds of reference. Most lines come out right. A few don't: a word said twice, or a short sentence swallowed. This post is the check I put in front of it.

## Why the model repeats words

Chatterbox, like most recent TTS models, is autoregressive: it generates speech tokens one after the other, and each one depends on the ones before. Sampling is random (temperature 0.8 here). Most of the time that randomness gives natural variation. Sometimes it loops on a sound and you hear a word twice, or it ends a short sentence too early. The same text with another seed usually comes out fine.

That last point is the whole idea: the error is not in the text, it is in one draw. So you don't fix it by editing the script. You draw again.

## One line at a time, never the whole file

The first rule is structural. Every line of the script is generated on its own, with the same reference voice, then trimmed and joined with pauses. Two reasons:

- A mistake costs one line, not the episode. Regenerating 5 seconds is cheap. Regenerating 10 minutes is not.
- Whisper is less reliable on long files. On one long narration in French, whisper skipped a whole sentence that was clearly in the audio: transcribed alone, the sentence was there. A check that runs on the whole file blames the voice for the transcriber's mistakes.

Each generated line is cached under a hash of its text and settings, so a rerun only regenerates the lines that changed or that I deleted from the cache.

## Scoring a line against the script

The check transcribes the line with whisper.cpp (the small model, on CPU) and compares words:

```python
def verify(a, text):
    """Score 0-1: how close the whisper transcript is to the script (numbers ignored), minus repeats."""
    # ... write the line to a 16 kHz wav, run whisper-cli on it ...
    r = [w for w in _norm(text) if w not in NUMS]
    h = [w for w in _norm(hyp) if not w.isdigit() and w not in NUMS]
    sc = difflib.SequenceMatcher(a=r, b=h, autojunk=False).ratio()
    rep = sum(1 for i in range(1, len(h)) if h[i] == h[i - 1] and not (i < len(r) and r[i] == r[i - 1]))
    return sc - 0.15 * rep
```

Three details made the score usable:

**Normalize both sides.** Lowercase, strip accents, keep letters and digits. Punctuation and capital letters are not errors.

**Ignore numbers.** The script writes "dos mil nueve" in words, because that is what the voice must say. Whisper writes "2009". Counting that as three wrong words would fail every line with a date. So number words are removed from the script side and digits from the transcript side. That is a blind spot (a wrong number would pass) that I accept, because dates are checked when I read the script.

**Penalize repeats explicitly.** A sequence ratio barely moves when one word is doubled in a long line. So every word that appears twice in a row in the transcript, when the script doesn't have it twice at that spot, costs 0.15. One stutter is enough to push a line below the threshold.

## Regenerate with another seed

The generation loop:

```python
for k in range(3 if "--verify" in sys.argv else 1):
    torch.manual_seed(CB_SEED + 100 * k)
    a = CB.generate(text, language_id=CB_LANG, audio_prompt_path=CB_REF,
                    exaggeration=ex, cfg_weight=cfg, temperature=CB_T).squeeze().cpu().numpy()
    sc = verify(a, text) if "--verify" in sys.argv else 1.0
    if best is None or sc > best[0]: best = (sc, a)
    if sc >= 0.85: break
```

Up to three seeds. Stop at the first one that scores 0.85 or more. Otherwise keep the best of the three, and print it so I know which lines to listen to first:

```text
  vérif 1.00 essais 1 | Un barco navega solo... en mitad del Atlántico.
  vérif 0.86 essais 3 | Seguramente ya has oído hablar de él.
  vérif 1.00 essais 1 | Pero... ¿sabes que buena parte de lo que se cuenta sobre est
```

That is a real rerun from December 10, on a one minute Spanish intro: after a first pass, the faulty lines were removed from the cache and generated again with the check on. Two came out right at once. One needed all three seeds and still scored 0.86, just above the threshold. That is the line to listen to.

On three other test voices, the same 8-line intro gave seven lines at 1.00 and one at 0.89, all on the first seed. The check costs one whisper run per attempt, on a clip of a few seconds, next to a generation step that is much heavier on a CPU.

## What whisper cannot catch

Whisper is a language model as much as a listener. It hears what a sentence should probably be. That has two consequences.

**It fixes names on its own.** In the French narration, a biblical name was mispronounced, "Ka-ign" instead of the right vowel. Whisper, small or large, wrote the correct name every time, whatever the voice said. For pronunciation I use a phoneme recognizer instead (wav2vec2 trained to output IPA), calibrated on a voice that says the name correctly. It showed the difference at once, and the fix was in the script: writing the name as two ordinary words the model pronounces right, only in the text the voice reads.

**It doesn't hear tone.** A line can be word-perfect and sound wrong: too fast, flat, a pause in the wrong place, a voice that changes color. The transcript check is a filter for word errors, not a replacement for listening. For voice changes I use a different measure, [speaker similarity against a reference, every 30 seconds](https://meridianbuild.dev/blog/detect-voice-drift-in-text-to-speech-speaker-similarity/).

## What I'd keep from this

- Generate narration line by line, cache each line, and assemble at the end.
- Transcribe each line, not the whole file: long transcriptions have their own errors.
- Normalize, ignore what the script spells out (numbers), and penalize repeated words explicitly.
- Regenerate with a new seed under a threshold, keep the best, and print the scores.
- Use a phoneme recognizer for pronunciation. Whisper corrects names for you.
- Listen to the lowest scores first. The check orders your listening, it doesn't replace it.

The voice model choice behind this, and why I couldn't use the first one I tried, is in [the code was Apache 2, the weights were not](https://meridianbuild.dev/blog/the-code-was-apache-2-the-weights-were-not/). And the habit of checking AI output with a fixed list before it ships is the same one as in [a QA checklist for a recurring AI character](https://meridianbuild.dev/blog/qa-checklist-for-a-recurring-ai-character/).

## FAQ

**Why does my text-to-speech model repeat words?**
Autoregressive TTS models sample speech tokens one after the other. A bad draw can loop on a sound or end a sentence early. The same text with another seed usually comes out right.

**How do I detect repeated or missing words in generated speech automatically?**
Transcribe each generated line with a speech recognizer such as whisper, compare the words with the script after normalizing both, and add a penalty for words repeated in the transcript but not in the script.

**Can whisper check pronunciation?**
Not reliably. It tends to write the word it expects, especially names. Use a phoneme recognizer for pronunciation.
