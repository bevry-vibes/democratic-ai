---
license: apache-2.0
language:
- en
library_name: icefall
pipeline_tag: automatic-speech-recognition
tags:
- speech-recognition
- streaming
- zipformer
- transducer
- on-device
- webassembly
datasets:
- openslr/librispeech_asr
model-index:
- name: sanoASR-5M
  results:
  - task: {type: automatic-speech-recognition}
    dataset: {name: LibriSpeech dev-clean, type: openslr/librispeech_asr, split: validation.clean}
    metrics:
    - {type: wer, value: 6.72, name: streaming 320 ms, int8}
    - {type: wer, value: 4.98, name: second pass, int8}
  - task: {type: automatic-speech-recognition}
    dataset: {name: LibriSpeech dev-other, type: openslr/librispeech_asr, split: validation.other}
    metrics:
    - {type: wer, value: 16.11, name: streaming 320 ms, int8}
    - {type: wer, value: 12.01, name: second pass, int8}
- name: sanoASR-2M
  results:
  - task: {type: automatic-speech-recognition}
    dataset: {name: LibriSpeech dev-clean, type: openslr/librispeech_asr, split: validation.clean}
    metrics:
    - {type: wer, value: 11.29, name: streaming 320 ms, int8}
    - {type: wer, value: 8.89, name: second pass, int8}
  - task: {type: automatic-speech-recognition}
    dataset: {name: LibriSpeech dev-other, type: openslr/librispeech_asr, split: validation.other}
    metrics:
    - {type: wer, value: 23.47, name: streaming 320 ms, int8}
    - {type: wer, value: 19.08, name: second pass, int8}
---

# sanoASR: streaming English speech recognition in 2.6 MB and 6.7 MB

sanoASR (सानो, "small" in Nepali) is a pair of tiny streaming English speech recognizers from Ampixa Labs.
They write text while you speak, in 320 ms chunks, then a second pass over the whole utterance fixes the
mistakes once you stop. They run on a CPU or in a browser tab, with no GPU and no server.

| Model | Parameters | int8 file | Streaming WER, dev-clean / dev-other | Second pass, dev-clean / dev-other |
|---|---:|---:|---:|---:|
| **sanoASR-5M** | 5,541,191 | 6.7 MB | **6.72% / 16.11%** | **4.98% / 12.01%** |
| **sanoASR-2M** | 1,985,689 | 2.6 MB | 11.29% / 23.47% | 8.89% / 19.08% |

Word error rate on the full LibriSpeech dev sets (2,703 and 2,864 utterances), int8 weights, greedy decoding,
no language model, measured with the Ampixa ratna-rt runtime. The browser (WebAssembly) build gives the same
results within 0.05 points on dev-clean (5M: 6.71% / 4.98%, 2M: 11.34% / 8.88%).

<video src="https://huggingface.co/ampixa/sanoasr/resolve/main/media/sanoasr-16x9.mp4" controls playsinline width="100%"></video>

_sanoASR in 44 seconds. The transcript is real sanoASR-5M output on a LibriSpeech dev-clean clip; the narration is an AI clone of our own voice._

- **Try it:** [Ampixa playground](https://ampixa.com/playground/#/sanoasr) or the [sanoASR demo Space](https://huggingface.co/spaces/ampixa/sanoasr-demo), runs entirely in your browser.
- **Write-up:** [Conformer vs Zipformer vs Zapformer at 2M](https://ampixa.com/blog/conformer-vs-zipformer-vs-zapformer-at-2m/).

## What is in this repo

```
sanoasr-5m/  sanoasr-5m.i8.rtw   6,720,512 B   int8 weights for ratna-rt (browser / C runtime)
             sanoasr-5m.f32.rtw 22,328,704 B   fp32 weights for ratna-rt
             pytorch/pretrained-epoch-30-avg-10.pt   icefall checkpoint (averaged epochs 21-30)
             pytorch/args.txt    exact model arguments
             tokens.txt, bpe.model   500-piece BPE vocabulary
sanoasr-2m/  same layout (2,597,440 B int8, 8,034,432 B fp32)
```

SHA-256 of every model file is in `SHA256SUMS`. `media/` holds the demo video (16:9 and 9:16).

## Model

Causal (streaming) [Zipformer](https://arxiv.org/abs/2310.11230) transducer from the
[icefall](https://github.com/k2-fsa/icefall/tree/f3353b772b0f8f4c7b0c74dc091ebbb0f2d417bf/egs/librispeech/ASR/zipformer)
recipe (commit `f3353b77`), shrunk to two sizes:

| | sanoASR-5M | sanoASR-2M |
|---|---|---|
| Encoder layers per stack (6 stacks) | 2,2,2,2,2,2 | 1,1,1,1,1,1 |
| Encoder dims | 96,128,128,128,128,96 | 80,96,96,96,96,80 |
| Feed-forward dims | 256,256,384,384,256,256 | 160,192,256,256,192,160 |
| Decoder / joiner dim | 192 | 160 |
| Multiply-adds per second of audio (conv + linear, attention excluded) | 214 M | 170 M |

Input is 80-bin log-mel at 100 Hz, output 25 frames/s, a stateless 2-token prediction network and a 500-piece BPE
vocabulary (the vocabulary of the public icefall 6M LibriSpeech+GigaSpeech streaming model). Streaming uses 320 ms
chunks with 128 frames of left context; the first chunk needs about 470 ms of audio because of front-end look-ahead.

## Training

LibriSpeech 960 h only (no speed perturbation, no noise augmentation, no distillation), pruned RNN-T loss,
SpecAugment, 30 epochs on one RTX 4090 (about 16-17 GPU-hours each), seed 42, final weights averaged over epochs
21-30. Trained with random chunk sizes, so the PyTorch checkpoint also streams at other latencies. icefall streaming
greedy WER (dev-clean / dev-other): 5M 6.60 / 16.10 at 320 ms and 5.90 / 14.76 at 640 ms; 2M 11.15 / 23.63 and
10.19 / 21.95.

## Use it

**Browser.** The [demo Space](https://huggingface.co/spaces/ampixa/sanoasr-demo) runs ratna-rt compiled to
WebAssembly (about 110 KB) with these `.rtw` files. Audio never leaves the device.

**PyTorch (icefall).** Load `pytorch/pretrained-epoch-30-avg-10.pt` with icefall's
`egs/librispeech/ASR/zipformer` recipe at commit `f3353b77`, passing the arguments in `pytorch/args.txt` plus
`--causal 1`, and decode with `streaming_decode.py --chunk-size 16 --left-context-frames 128`.

## Limits

- **Read English audiobooks only.** Conversational, accented, noisy or far-field speech is much worse: the 2M model
  scores 40% WER on VoxPopuli (European Parliament speech).
- **No punctuation or capitals**, and no language model.
- **One seed, LibriSpeech dev sets only.** No LibriSpeech test set was scored.
- **Not tested on a phone or a microcontroller yet.** It runs faster than real time in a desktop browser (5.6x live on an i5-10400); no phone or MCU timing exists.

## Licence and credit

Weights and code: Apache-2.0. Trained on [LibriSpeech](https://www.openslr.org/12) (CC BY 4.0,
Panayotov et al., 2015). Architecture and training recipe from [icefall](https://github.com/k2-fsa/icefall)
(Apache-2.0). Made by [Ampixa Labs](https://ampixa.com).
