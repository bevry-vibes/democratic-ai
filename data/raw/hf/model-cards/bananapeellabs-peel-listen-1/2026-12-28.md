---
license: apache-2.0
language:
  - en
pipeline_tag: automatic-speech-recognition
library_name: sherpa-onnx
base_model: SpeedAudio261119/SpeedASR-v1-65M
base_model_relation: finetune
datasets:
  - speechbrain/LoquaciousSet
  - openslr/librispeech_asr
  - edinburghcstr/ami
  - microsoft/NOTSOFAR
  - keithito/lj_speech
  - AmazonScience/massive
  - OpenAssistant/oasst1
metrics:
  - wer
tags:
  - onnx
  - sherpa-onnx
  - zipformer
  - asr
  - speech-recognition
  - speech-to-text
  - voice-assistant
  - on-device
thumbnail: https://huggingface.co/BananaPeelLabs/peel-listen-1/resolve/main/assets/social.png
widget:
  - example_title: A question in noise
    src: https://huggingface.co/BananaPeelLabs/peel-listen-1/resolve/main/samples/question-in-noise.wav
    output:
      text: How many liters are there in 53 tablespoons?
  - example_title: Someone talking in the background
    src: https://huggingface.co/BananaPeelLabs/peel-listen-1/resolve/main/samples/background-talker.wav
    output:
      text: And what a coat sir. Set alarm for 7 am.
---

<img src="assets/banner.png" alt="A banana peel wearing headphones. Peel Listen 1, English speech to text in a 46 MB download. Average accuracy on seven public English tests. Peel Listen 1 at 46 MB gets 93.2%, Whisper large-v3 at 3.1 GB 92.2%, Canary at 3.9 GB 92.1%, VibeVoice ASR at 16.7 GB 91.8%, Whisper turbo at 1.6 GB 91.6%, and Telegram's TinyASR at 32 MB 85.3%.">

<a href="https://huggingface.co/spaces/BananaPeelLabs/peel-listen-1" style="display: inline-block;"><img src="assets/try-it.png" width="340" alt="Try it in your browser" style="display: inline-block; vertical-align: middle; margin: 6px 4px 6px 0;"></a> <a href="https://peel.bot/docs/models/listen-1" style="display: inline-block;"><img src="assets/docs.png" width="230" alt="Read the docs" style="display: inline-block; vertical-align: middle; margin: 6px 4px 6px 0;"></a>

In the browser demo, press a button, talk, and see your words. It downloads 61 MB the first time, then runs on your own computer.

Peel Listen 1 turns English speech into text. It doesn't support other languages. It runs on an ordinary processor, with no graphics card, and the smallest version is a 46 MB download. On a desktop PC, a 10-second recording takes about 0.2 seconds.

- **More accurate than every open model under 100 million parameters on the [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard).** Peel Listen 1 has 65 million. In our own tests, the 71 MB version averages 93.5% on the leaderboard's seven public English tests. The next best, SpeedASR, averages 93.1%.
- **More accurate than Whisper large-v3.** Even the 46 MB version averages 93.2% on the same tests. Whisper large-v3 averages 92.2%, and its download is 67 times the size.
- **Small for its accuracy.** The leaderboard lists 59 open models. Every one that scores higher is a download of 156 MB or more.
- **Good in noise.** It is 81.9% accurate on noisy voice commands. The next best of the six small models we tested is 71.4% accurate.

We made it for Peel, our home voice assistant. We started from [SpeedASR-v1-65M](https://huggingface.co/SpeedAudio261119/SpeedASR-v1-65M) by SpeedAudio and trained it further.

## Hear it

<audio controls><source src="https://huggingface.co/BananaPeelLabs/peel-listen-1/resolve/main/samples/question-in-noise.wav" type="audio/wav"></audio>

| Model | What it wrote |
|---|---|
| **Peel Listen 1**, 46 MB | How many liters are there in 53 tablespoons? |
| SpeedASR, 77 MB | How many liters are there in fifty three table schools? |
| Parakeet 110M, 136 MB | How many litres are there in fifty three ten schools? |
| Whisper small, 376 MB | How many e-ders are there in 53? |

It still makes mistakes. In the next recording, someone says "Set alarm for seven a.m." while another person talks.

<audio controls><source src="https://huggingface.co/BananaPeelLabs/peel-listen-1/resolve/main/samples/background-talker.wav" type="audio/wav"></audio>

Peel Listen 1 wrote both voices down: "And what a coat sir. Set alarm for 7 am."

We picked these two from the 1,880 recordings in our noise test, because one shows a clear win and the other a clear mistake. Found a recording it gets wrong? Tell us in the [Community tab](https://huggingface.co/BananaPeelLabs/peel-listen-1/discussions).

## Use it

This is the short version. The [docs](https://peel.bot/docs/models/listen-1) also cover voice commands for your own project, every setting, and fixes for common problems.

```bash
pip install sherpa-onnx soundfile numpy huggingface_hub
hf download BananaPeelLabs/peel-listen-1 peel_listen.py samples/question-in-noise.wav --local-dir .
python peel_listen.py samples/question-in-noise.wav
```

The last command prints "How many liters are there in 53 tablespoons?" The first run downloads the 46 MB model. After that, it works without internet.

### In Python

Keep `peel_listen.py` in your project folder and import it:

```python
from peel_listen import PeelListen

model = PeelListen()
print(model.transcribe("recording.wav"))
```

`transcribe` takes a file path, the bytes of a sound file, or a NumPy array of samples, of any length. If an array isn't 16,000 samples per second, add its rate: `transcribe(samples, rate=48000)`.

It reads WAV, MP3, FLAC, and OGG files. For other kinds, such as the M4A files that iPhones record, install [ffmpeg](https://ffmpeg.org/download.html).

`PeelListen` has three settings you may want:

- `PeelListen("71mb")` loads the 71 MB version.
- `PeelListen(words=["Bob Seger", "Kubernetes"])` listens for names and terms it would otherwise misspell.
- `PeelListen(digits=False)` writes numbers as words: "fifty three" instead of "53".

### From a microphone

```bash
pip install sounddevice
python peel_listen.py --mic
```

Words appear while you talk, and the sentence is finished when you pause. On Linux, run `sudo apt install libportaudio2` first. In your own code, you get each finished sentence:

```python
for sentence in model.listen():
    print(sentence)
```

A sentence ends after 0.8 seconds of quiet. For faster answers to short commands, use `listen(pause=0.5)`. To get the words so far while someone is still talking, pass a function: `listen(on_change=print)`.

### From any other language

Start the local server:

```bash
python peel_listen.py --serve
```

It takes the same requests as OpenAI's transcription API, at `http://127.0.0.1:8123/v1`. In JavaScript, `file` is a recording from a file picker, a browser recorder, or `openAsBlob` in Node:

```js
const form = new FormData();
form.append("file", file);
const reply = await fetch("http://127.0.0.1:8123/v1/audio/transcriptions", { method: "POST", body: form });
const { text } = await reply.json();
```

If your project already uses OpenAI's library, change only the address:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8123/v1", api_key="none")
print(client.audio.transcriptions.create(model="peel-listen-1", file=open("recording.wav", "rb")).text)
```

Only your own computer can reach the server. To let other devices on your network use it, add `--host 0.0.0.0`. The server has no password, so do this only on a network you trust.

### In every project on your computer

Download the folder once and install it. Then `from peel_listen import PeelListen` works everywhere, without copying the file.

```bash
hf download BananaPeelLabs/peel-listen-1 --exclude "71mb/*" --exclude "assets/*" --local-dir peel-listen-1
pip install -e "./peel-listen-1[mic]"
```

## Choose a version

Pick `71mb` unless the download has to be as small as possible. It is more accurate, and faster on one thread.

| Version | Weights | Accuracy | Word error rate | Speed, 1 thread | Speed, 3 threads | Memory |
|---|---|---|---|---|---|---|
| `46mb` | 4-bit | 93.2% | 6.83% | 0.40 s | 0.22 s | 191 MB |
| `71mb` | 8-bit | 93.5% | 6.49% | 0.25 s | 0.19 s | 199 MB |

Speed is the time for a 10-second recording on a Windows PC with an AMD Ryzen 5 7600X. Memory is for the same recording with three threads, on top of what an empty Python program uses.

## How it compares

Word error rate counts the words a model gets wrong, leaves out, or adds, as a share of the words spoken. Accuracy on this page is 100 minus that number. All Peel Listen 1 scores are our own runs, not official leaderboard entries.

### Against Whisper large-v3

<img class="dark:hidden" src="assets/whisper-light.png" alt="Peel Listen 1 at 46 MB against Whisper large-v3 on seven tests. Peel Listen 1 is ahead by 5.2 points on meetings, 1.9 on noisy audio, 0.9 on parliament speeches, 0.5 on earnings calls, and 0.4 on web audio. Whisper is ahead by 0.8 points on accents and 0.9 on company calls.">
<img class="hidden dark:block" src="assets/whisper-dark.png" alt="Peel Listen 1 at 46 MB against Whisper large-v3 on seven tests. Peel Listen 1 is ahead by 5.2 points on meetings, 1.9 on noisy audio, 0.9 on parliament speeches, 0.5 on earnings calls, and 0.4 on web audio. Whisper is ahead by 0.8 points on accents and 0.9 on company calls.">

Whisper large-v3 is better on accents and company calls. It also handles 99 languages, and Peel Listen 1 handles one.

### Against small and large models

<img class="dark:hidden" src="assets/table-light.png" alt="Accuracy of ten models on each of the seven leaderboard tests. The same scores are in the table below, as word error rates.">
<img class="hidden dark:block" src="assets/table-dark.png" alt="Accuracy of ten models on each of the seven leaderboard tests. The same scores are in the table below, as word error rates.">

Three models with fairly small downloads score higher than both of our versions: Skim, Kroko ASR XL, and Phonon 2.5 English. They have 460, 150, and 600 million parameters, and Peel Listen 1 has 65 million. Each is more than twice the download of our 71 MB version.

<details>
<summary>Every score, as word error rates</summary>

Lower is better. The names under the headings are the leaderboard's names for the tests.

| Model | Parliament<br>VoxPopuli | Company calls<br>SPGISpeech | Accents<br>Monsoon | Earnings calls<br>Earnings-22 | Web audio<br>GigaSpeech | Meetings<br>AMI | Noisy audio<br>URGENT 2024 | Average |
|---|---|---|---|---|---|---|---|---|
| Skim, 220 MB | 1.60 | 2.20 | 2.94 | 5.07 | 7.31 | 7.86 | 8.57 | 5.08 |
| Kroko ASR XL, 157 MB | 2.41 | 2.99 | 4.08 | 6.51 | 7.61 | 7.68 | 10.58 | 5.98 |
| Parakeet v3, 2.5 GB | 3.04 | 3.56 | 3.96 | 5.81 | 7.75 | 9.01 | 11.50 | 6.38 |
| Phonon 2.5 English, 158 MB | 2.29 | 3.32 | 4.47 | 6.20 | 7.99 | 8.68 | 12.30 | 6.46 |
| **Peel Listen 1**, 71 MB | 3.55 | 3.56 | 4.35 | 7.04 | 7.81 | 8.06 | 11.07 | 6.49 |
| **Peel Listen 1**, 46 MB | 3.66 | 3.65 | 4.71 | 7.53 | 7.95 | 8.47 | 11.85 | 6.83 |
| SpeedASR, 263 MB | 3.27 | 3.89 | 4.46 | 6.78 | 8.07 | 9.48 | 12.34 | 6.90 |
| Whisper large-v3, 3.1 GB | 4.53 | 2.71 | 3.95 | 7.99 | 8.35 | 13.63 | 13.73 | 7.84 |
| VoxNexus, 98 MB | 3.37 | 3.57 | 4.52 | 9.76 | 8.46 | 10.96 | 15.54 | 8.03 |
| TinyASR, 32 MB | 4.65 | 5.64 | 12.00 | 18.10 | 13.08 | 24.89 | 24.66 | 14.72 |

</details>

### By number of parameters

<img src="assets/squares.png" alt="Three squares sized by number of parameters. Peel Listen 1 at 71 MB has 65 million and is 93.5% accurate. Parakeet v3 has 600 million and is 93.6% accurate. Granite Speech 4.1 has 2 billion and is 93.6% accurate.">

Download sizes depend on how a model is stored, and most of these models could be compressed too. The number of parameters doesn't change with storage, so it is the fairer way to compare size.

### In noise

<img class="dark:hidden" src="assets/noise-light.png" alt="Accuracy on noisy voice commands, six small models. Peel Listen 1 at 46 MB gets 81.9%, SpeedASR at 77 MB 71.4%, Whisper small at 376 MB 67.9%, Parakeet 110M at 136 MB 65.1%, Whisper base at 161 MB 54.6%, and Moonshine base at 141 MB 29.5%.">
<img class="hidden dark:block" src="assets/noise-dark.png" alt="Accuracy on noisy voice commands, six small models. Peel Listen 1 at 46 MB gets 81.9%, SpeedASR at 77 MB 71.4%, Whisper small at 376 MB 67.9%, Parakeet 110M at 136 MB 65.1%, Whisper base at 161 MB 54.6%, and Moonshine base at 141 MB 29.5%.">

The 71 MB version is 83% accurate here. We haven't tested large models, such as Whisper large-v3, on these recordings.

This test suits Peel Listen 1. We trained it on computer-voice commands about timers, alarms, units, and math, and the test asks about the same things. Expect a smaller lead on other requests.

## How we tested

**Leaderboard tests.** We ran both versions in sherpa-onnx 2.0.4 with a beam of four and scored them with the leaderboard's text rules. We scored the model's own words, before the included code turns numbers into digits. The averages leave out the leaderboard's two private tests. The other models' scores are the leaderboard's, from 27 December 2026. Sizes are the files each model needs to run, as its authors published them.

**Noise test.** We took 1,880 real commands spoken by 84 people from [Timers and Such](https://zenodo.org/records/4623772). To each one we added room echo, plus noise, music, or another voice 3 to 12 dB quieter than the speaker. We never trained on these recordings, or on the noises and rooms we added. The noises we did train on come from the same collections. Every model ran in sherpa-onnx as a compressed version. Peel Listen 1 and SpeedASR used a beam of four, and the others used their default single guess.

## How we trained it

We trained every layer of SpeedASR-v1-65M for a little over two hours on one NVIDIA DGX Spark. The training set was about 600 hours of speech: audiobooks, web videos, parliament speeches, volunteers reading aloud, meetings, and voice commands read by computer voices. We mixed in noise, music, and room echo.

Some of these sources also supply a leaderboard test. We used only their training parts, and removed training clips that matched a test sentence. Test clips of one to three words were too short to check. SpeedASR's authors haven't published their training data. They say they left the leaderboard tests out.

## Credits and license

You can use, change, and sell this model under the [Apache License 2.0](LICENSE). The model it is built on has the same license.

- **Base model.** [SpeedASR-v1-65M](https://huggingface.co/SpeedAudio261119/SpeedASR-v1-65M) by SpeedAudio (Apache 2.0). We trained it further, then converted it to 8-bit and 4-bit ONNX. Its design is the Zipformer from [icefall](https://github.com/k2-fsa/icefall) (Apache 2.0).
- **Speech.** [Loquacious](https://huggingface.co/datasets/speechbrain/LoquaciousSet) (CC BY 3.0 and 4.0: Libriheavy, People's Speech, YODAS, VoxPopuli, Common Voice 18), [LibriSpeech](https://www.openslr.org/12), [AMI](https://groups.inf.ed.ac.uk/ami/corpus/), [ICSI Meeting Corpus](https://groups.inf.ed.ac.uk/ami/icsi/), and [NOTSOFAR-1](https://github.com/microsoft/NOTSOFAR1-Challenge) (all CC BY 4.0), and [LJSpeech](https://keithito.com/LJ-Speech-Dataset/) (public domain).
- **Transcripts.** [Cohere Transcribe 2 nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) (Apache 2.0) wrote the text for unlabeled speech. [punctuation_fullstop_truecase_english](https://huggingface.co/1-800-BAD-CODE/punctuation_fullstop_truecase_english) (Apache 2.0) added capitals and punctuation.
- **Practice commands.** The sentences come from [MASSIVE](https://github.com/alexa/massive) (CC BY 4.0), [OpenAssistant oasst1](https://huggingface.co/datasets/OpenAssistant/oasst1) (Apache 2.0), and [Wikidata](https://www.wikidata.org/) names (CC0). [Kokoro 82M](https://huggingface.co/hexgrad/Kokoro-82M) voices (Apache 2.0) read them.
- **Noise and echo.** [MUSAN](https://www.openslr.org/17) (CC BY 4.0) and [RIRS_NOISES](https://www.openslr.org/28) (Apache 2.0).
- **Voice detector.** [Silero VAD](https://github.com/snakers4/silero-vad) v4 ([MIT](https://huggingface.co/BananaPeelLabs/peel-listen-1/blob/main/LICENSE-silero-vad)) notices when someone is talking. Only the microphone code uses it.
- **Sample recordings and noise test.** [Timers and Such](https://zenodo.org/records/4623772) by Loren Lugosch and others (CC0), mixed with the noise and echo above.
