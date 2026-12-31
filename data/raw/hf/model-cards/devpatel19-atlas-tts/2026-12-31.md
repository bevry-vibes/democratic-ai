---
language: [en]
license: apache-2.0
pipeline_tag: text-to-speech
base_model: oddadmix/tiny-voca-english
tags: [text-to-speech, tts, cpu, on-device, small-model, streaming, blood]
---

![atlas-tts](logo/wordmark.png)

# atlas-tts

A small English voice that runs on one processor core, no GPU. On an M5 Pro MacBook, one core makes 2,923 seconds of speech per second. All 18 cores together read *War and Peace*, 53 hours of speech, in 6.7 seconds.

| At a glance | atlas-tts |
|---|---|
| Parameters | 945,296 |
| Download | 8 MB, with everything it needs |
| Speed on a Mac | 2,923x real time, one M5 Pro core |
| First sound on a Mac | 0.34 ms, same core |
| Speed on a server | 752x real time, one AMD EPYC 7B12 core |
| Naturalness | 4.54 out of 5 (UTMOS, a software score) |
| Words misheard | 4.1% by a speech recogniser over five short texts, mostly how it writes numbers |
| Sound | 24 kHz, mono, one voice |
| Runs on | Apple silicon Macs (macOS 15 or later) and x86-64 Linux with AVX2 and glibc 2.34 or later (Ubuntu 22.04, Debian 12) |
| GPU | Not needed |

## Listen

**Hi, I'm ready when you are.**

<audio controls src="https://huggingface.co/devpatel19/atlas-tts/resolve/main/samples/short.wav"></audio>

**The weather in Munich looks clear today, so it is a good afternoon for a long walk with the dog.**

<audio controls src="https://huggingface.co/devpatel19/atlas-tts/resolve/main/samples/medium.wav"></audio>

**Your appointment is on March 14th at 3:45 p.m., and the total cost is $1,280.50, including 19% VAT.**

<audio controls src="https://huggingface.co/devpatel19/atlas-tts/resolve/main/samples/numbers.wav"></audio>

**Do you want me to book the table for eight people, or should I wait until you check with your friends?**

<audio controls src="https://huggingface.co/devpatel19/atlas-tts/resolve/main/samples/question.wav"></audio>

**Before we start the review, let me summarize the main points from yesterday's meeting. The team agreed to move the release by one week, because the new speech model still needs more testing on slower devices. After that, we will collect feedback from early users and decide which features stay in the final version.**

<audio controls src="https://huggingface.co/devpatel19/atlas-tts/resolve/main/samples/long.wav"></audio>

Straight from the engine, not edited.

## Use it

Mac with Apple silicon, or x86-64 Linux. Python 3.9 or later.

```bash
pip install https://huggingface.co/devpatel19/atlas-tts/resolve/main/dist/atlas_tts-0.1.0-py3-none-any.whl
python -m atlas_tts "It's 2:30 p.m. and 25% colder." hello.wav
```

```python
from atlas_tts import Atlas

voice = Atlas()
voice.save("Hello from a very small voice.", "hello.wav")

for piece in voice.stream("Played while the rest is still being made."):
    ...  # 16-bit samples at 24 kHz, as bytes
```

It needs no other packages and downloads nothing when it runs. One `Atlas()` uses one core. Make several to use more: all 18 cores of my M5 Pro do about 10 times the work of one.

## Results

One core each, same texts, taking turns on the same computer.

| Model | Mac speed | Mac first sound | Server speed | Server first sound | Naturalness (UTMOS) |
|---|---|---|---|---|---|
| **atlas-tts** | **2,923x** | 0.34 ms | **752x** | 1.70 ms | **4.54** |
| [mesm-tts](https://huggingface.co/mesmertech/mesm-tts) v5.9 turbo | 1,914x | 0.88 ms | 435x | 4.02 ms | 4.34 |
| mesm-tts v5.9 HQ | 1,472x | 1.10 ms | 323x | 5.09 ms | 4.41 |
| [Pingo](https://huggingface.co/semfence/pingo-en-edge) | 1,174x | **0.24 ms** | 587x | **0.44 ms** | 4.25 |
| [stealth-tts](https://huggingface.co/shadow-line/stealth-tts) | 654x | 0.51 ms | 354x | 0.82 ms | 4.18 |

The Mac is an M5 Pro and the server is an AMD EPYC 7B12. In the charts, the dashed line marks the models that nothing else I tested beats at both things.

![Speed of 17 setups on one MacBook core](charts/speed.png)
![Naturalness and speed on one MacBook core](charts/naturalness-speed.png)
![Naturalness and speed on one server core](charts/naturalness-speed-server.png)
![Naturalness and first sound on one MacBook core](charts/naturalness-first-sound.png)
![Naturalness and size](charts/naturalness-size.png)

### How I measured

The texts and timing code are from Eren Gölge's [Small CPU TTS Benchmark](https://erogol.com/small_tts_bench/). I ran every model myself and took the middle of three rounds on the Mac and five on the server. These are my numbers, not Eren's.

I ran 17 setups on the Mac: the fastest ones on that page, a few well-known slower ones, and the newest mesm-tts. On the server I ran eight. Two were held back on the Mac: mesm-tts v5.9 runs as WebAssembly, and stealth-tts has no fast Mac version.

Speeds change a lot between processors. Pingo's own page reports over 800x on a desktop Ryzen, for example, so only compare numbers from the same machine. To run it yourself, see [`benchmark/`](benchmark).

## How it works

1. **Reading.** Numbers, dates, money and names become the sounds a person would say.
2. **The model.** For each small slice of time it picks 135 settings, such as pitch and tone.
3. **The sound.** Simple maths turns those settings into audio, so the network never has to produce the sound itself.

I built the engine in [Blood](https://github.com/anomalyco/blood), with a little C for matrix products. The source is in [`engine/`](engine), and `engine/build.sh` builds it.

## Training

The model is distilled: it learned by copying the settings that [tiny-voca-english](https://huggingface.co/oddadmix/tiny-voca-english) (4.54M parameters) picks for one of its voices. The text was 411,468 sentences from 34 Project Gutenberg books and Wikipedia. I trained it on one M5 Pro MacBook, and used no human recordings.

## Limits

- English only, one voice.
- It isn't the most natural voice. Kokoro sounds more natural to me. On DNSMOS, another software score, atlas-tts gets 3.93, mesm-tts 4.06 to 4.09 and Kokoro 4.23.
- The 4.54 comes from five short texts, so gaps of a few hundredths between models mean little.
- [Pingo](https://huggingface.co/semfence/pingo-en-edge) starts speaking sooner: 0.44 ms against 1.70 ms on the server. It also speaks faster, so for the same text the lead is smaller: 58 ms against 64 ms.
- Top speed needs the matrix unit in the newest Apple chips; I tested an M5 Pro. Older Macs use a slower path with the same sound. With the unit switched off, mine made 1,842x.
- No Windows, Intel Mac or ARM Linux version yet.

## Credits

The voice copies [tiny-voca-english](https://huggingface.co/oddadmix/tiny-voca-english) by oddadmix, which builds on
[tiny-voca](https://github.com/n4ze3m/tiny-voca) by Muhammed Nazeem. The text reader is a port of [dizione](https://github.com/n4ze3m/dizione), also by Muhammed.
All are Apache-2.0, and so is atlas-tts. See `NOTICE`.
