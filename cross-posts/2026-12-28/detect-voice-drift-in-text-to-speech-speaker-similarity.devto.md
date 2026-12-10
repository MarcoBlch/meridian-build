---
title: "How to Detect Voice Drift in Text-to-Speech: Speaker Similarity Every 30 Seconds With WavLM"
published: false
description: "A cloned or designed TTS voice can slowly turn into someone else over a long narration. To catch it before publishing, cut the audio into 30-second slices, compute a speaker embedding for each with WavLM, and compare every slice to a reference. The script, real scores from my tests, and why the absolute threshold lied to me."
tags: ai, python, machinelearning, audio
canonical_url: https://meridianbuild.dev/blog/detect-voice-drift-in-text-to-speech-speaker-similarity/
cover_image: https://meridianbuild.dev/og/detect-voice-drift-in-text-to-speech-speaker-similarity.png
---

> Originally published on [meridianbuild.dev](https://meridianbuild.dev/blog/detect-voice-drift-in-text-to-speech-speaker-similarity/), my build log for the products I'm building.

To detect voice drift in text-to-speech, cut the generated audio into 30-second slices, compute a speaker embedding for each slice with a speaker verification model such as WavLM, and compare every slice to the same reference with cosine similarity. A slice that scores clearly lower than the others is where the voice changed. Read the scores against other voices measured the same way, not against a fixed "same person" threshold.

I needed this for long narrations, around ten minutes per video episode, where the voice is either a clone of my own voice or a designed voice from a TTS model. Listening to every minute of every version is the honest check, but it doesn't scale, and the ear gets used to a voice that changes slowly. This post is the measurement I put in front of the listening.

## What voice drift sounds like

Drift is when the narrator stops sounding like the same person. It's not a mispronounced word. It's the color of the voice: a little darker after the first paragraph, a different age halfway through, a pitch that wanders.

I heard it before I could measure it. One voice I tested, designed from a text prompt ("male, middle-aged, low pitch"), sounded right for six seconds and then became someone else. I tried to fix it by cloning the voice from its own first six seconds. My first measurement said it was much better. The verdict after listening was that the voice still changed every few seconds, and that voice was dropped. The measurement had lied, which is why this post exists.

## Why my first measurement was wrong

That first measurement was spectral: per 5-second slice, median pitch, spectral centroid, and the cosine similarity of averaged MFCCs to the first slice. On the two versions of that voice:

| | Designed voice | Cloned from its first 6 s |
|---|---|---|
| Lowest MFCC similarity to the first slice | 0.856 | 0.926 |
| Spectral centroid, first slice then second | 1,038 then 541 Hz | 759 then 509 Hz |

The numbers improved, the voice didn't, at least not enough. MFCCs describe the sound of a slice: what is being said, how bright the recording is, how loud. They are not built to answer "is this the same speaker". The script's own header says it: a rough measure, not a real speaker embedding, only good to compare two files.

## Speaker similarity with WavLM

A speaker verification model is trained for exactly that question: map any recording of a person to a vector, so that two recordings of the same person land close together whatever they say. I use `microsoft/wavlm-base-plus-sv` through Hugging Face transformers. It runs on CPU. The whole script:

```python
# Speaker similarity (WavLM base plus SV, x-vector): cosine vs a reference.
import sys, torch, librosa
from transformers import AutoFeatureExtractor, WavLMForXVector

torch.set_num_threads(2)
fe = AutoFeatureExtractor.from_pretrained("microsoft/wavlm-base-plus-sv")
m = WavLMForXVector.from_pretrained("microsoft/wavlm-base-plus-sv").eval()

def emb(f):
    y, _ = librosa.load(f, sr=16000); y = y[:16000*30]
    with torch.no_grad():
        e = m(**fe(y, sampling_rate=16000, return_tensors="pt")).embeddings
    return torch.nn.functional.normalize(e, dim=-1)[0]

r = emb(sys.argv[1])
for f in sys.argv[2:]:
    print(f"{float(r @ emb(f)):.3f}  {f}")
```

Note the `y[:16000*30]`: each file is cut to its first 30 seconds. Run it on a ten minute file and you measure the first 30 seconds of it, and nothing else. That's the reason for the slices.

## Measuring a narration in 30-second slices

The slicing is ffmpeg, one 30-second file per slice, skipping a last piece shorter than 5 seconds:

```bash
for n in $(seq 0 $(( (${D%.*} - 5) / 30 ))); do
  ffmpeg -v error -y -ss $((n*30)) -t 30 -i "$2" "$T/t$(printf %03d $n).wav"
done
nice -n 19 python locuteur.py "$1" $T/t*.wav
```

`$1` is the reference, `$2` the narration, `D` its duration from ffprobe. The reference is what defines "the right voice":

- for a clone of my own voice, a clean real recording of me, 10 to 12 seconds;
- for a designed or built-in voice, there is no real person, so the reference is the first 10 seconds of the narration itself, and the question becomes "does it stay the voice it started as".

When I ran the slicing for this post, the first version of the script failed: it computed the loop bound with `bc`, which isn't installed on the machine. A check that has never run is not a check. The loop now uses shell arithmetic.

## What the scores looked like

A clone of my own voice in Spanish, made with Chatterbox, a one minute intro, against my real recording:

| Slice | Similarity |
|---|---|
| 0 to 30 s | 0.973 |
| 30 to 60 s | 0.971 |

Flat. Earlier clones of my voice, measured whole against the same kind of reference, gave the same picture: 0.976 to 0.986 for clones in French and Spanish, 0.984 for a cleaned reading of my real voice.

A built-in voice over a whole episode, about 9 minutes 30, against its own first 10 seconds:

| | Similarity |
|---|---|
| Slice 0 to 30 s (contains the reference itself) | 0.993 |
| The 18 other slices, lowest | 0.969 (6:00 to 6:30) |
| The 18 other slices, highest | 0.987 |

This voice cannot drift by construction: it is one fixed style vector, nothing is cloned. So this is the baseline, and it is useful precisely because of that. A voice that doesn't change at all still moves by about 0.02 from one slice to the next, just because the words and the intonation change.

## The threshold that lied

The model card gives about 0.86 as a "same speaker" threshold. Here is what other voices scored against my Spanish reference:

| Voice | Similarity to my reference |
|---|---|
| A built-in Spanish voice of another TTS engine | 0.824 |
| The prompt-designed voice from above | 0.899 |
| The same voice, cloned from its own first 6 s | 0.940 |

None of those is me. Two of them pass the threshold. The scale is compressed: on narration made by TTS and cleaned with the same filters, different voices land closer together than in the recordings the threshold was set on. Earlier, invented witness voices scored 0.82 to 0.85 against my French reference, so the gap between "me" and "not me" was there, but it was 0.1 wide, not the 0.5 you'd hope for.

So I stopped reading absolute values. What I read is:

1. **The spread across slices of one file.** A voice that can't drift moved within about 0.02 across 19 slices. A slice that falls clearly below that band is where I listen first.
2. **The gap to known other voices.** Each time I measure, I add one or two voices that are certainly not the target, through the same filters. If the narration's slices aren't clearly above them, the clone isn't the person.
3. **The ear, for the last word.** The score says where to listen. It doesn't say the voice is good.

## Effects matter too

The same measurement catches changes I make on purpose. A "warm" filter (gentle compression, low shelf, light saturation) left the similarity of a French clone at 0.976, unchanged. The same filter plus a pitch shift of 0.7 semitone down dropped it to 0.963. That's a deliberate change, and still the measurement saw it: anything that shifts pitch moves the voice away from the person, and you can see by how much before deciding.

## What I'd keep from this

- MFCC and pitch stats are not speaker identity. Use a speaker verification model.
- Check how much audio your embedding actually reads. Mine read 30 seconds, whatever the file length.
- Slice long narrations, score every slice against one reference, and look at the spread.
- Don't trust a "same speaker" threshold on synthetic audio. Measure voices that are not the target, through the same pipeline, and compare.
- Run the check once by hand before you trust it. Mine didn't run at all the first time.
- The score orders your listening. It doesn't replace it.

The words side of the same pipeline, catching repeated or skipped words line by line with whisper, is the next post. The license question that decided which voice models I could use at all is in [the code was Apache 2, the weights were not](https://meridianbuild.dev/blog/the-code-was-apache-2-the-weights-were-not/), and the same "measure, then look" habit for an AI character's face is in [a QA checklist for a recurring AI character](https://meridianbuild.dev/blog/qa-checklist-for-a-recurring-ai-character/).

## FAQ

**How do I measure if two audio clips are the same speaker?**
Compute a speaker embedding for each with a speaker verification model (for example WavLM base plus SV) and take the cosine similarity. Higher means more likely the same speaker.

**What similarity threshold means the same speaker with WavLM?**
The model's suggested value is around 0.86, but on TTS audio passed through the same filters, different voices can score above it. Calibrate with voices you know are different, measured the same way.

**Why measure in 30-second slices?**
Because drift happens over time, and because the embedding script reads only the first 30 seconds of a file. Slices show where in the narration the voice changed.
