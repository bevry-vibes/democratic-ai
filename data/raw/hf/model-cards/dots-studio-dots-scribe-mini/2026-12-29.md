---
license: apache-2.0
base_model: Qwen/Qwen3-ASR-1.7B
base_model_relation: finetune
pipeline_tag: automatic-speech-recognition
language:
  - zh
  - en
tags:
  - speaker-diarization
  - multi-speaker-asr
  - timestamps
  - dots-scribe
---

# dots.scribe-mini

[![dots.scribe-mini · BF16](https://img.shields.io/badge/dots.scribe--mini-BF16-624AFF.svg)](https://huggingface.co/dots-studio/dots.scribe-mini) [![ModelScope Mini BF16](https://img.shields.io/badge/ModelScope-Mini_BF16-624AFF.svg)](https://modelscope.ai/models/dots-studio/dots.scribe-mini) [![dots.scribe 30B BF16](https://img.shields.io/badge/dots.scribe-30B_BF16-007868.svg)](https://huggingface.co/dots-studio/dots.scribe) [![dots.scribe-fp8 30B FP8](https://img.shields.io/badge/dots.scribe--fp8-30B_FP8-0072B2.svg)](https://huggingface.co/dots-studio/dots.scribe-fp8)

English · [简体中文全文](./README_zh.md) · [dots.scribe collection](https://huggingface.co/collections/dots-studio/dotsscribe-6b23c70afeaa16e8424cd0a4)

**Up to 20 minutes with speech.cpp · Up to 40 minutes with offline vLLM**

**BF16 · Apache 2.0**

dots.scribe-mini transcribes Mandarin and English meetings. Each turn includes a speaker label, start and end times in seconds, and the spoken text. Labels are local to a recording. They do not identify people.

## Latest Update

> **We recommend 20-minute segments for long recordings with Mini.** [speech.cpp](https://github.com/studio-dots-ai/dots.scribe#mini-speech-cpp) accepts up to 20 minutes per call on Metal or CPU. [Offline vLLM](https://github.com/studio-dots-ai/dots.scribe#mini-40min) supports up to 40 minutes without extra flags, but evaluation at that length is still incomplete.

**2026-12-24** · Download the same **dots.scribe-mini BF16** checkpoint from [Hugging Face](https://huggingface.co/dots-studio/dots.scribe-mini/tree/main) or [ModelScope](https://modelscope.ai/models/dots-studio/dots.scribe-mini) to reproduce the benchmarks or [convert to GGUF and run locally](https://github.com/studio-dots-ai/dots.scribe#mini-speech-cpp).

**2026-12-23** · **[Download the updated Mini BF16 weights](https://huggingface.co/dots-studio/dots.scribe-mini/tree/main)**. Mini is based on [Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B). We distilled knowledge from [dots.scribe 30B](https://huggingface.co/dots-studio/dots.scribe) into Mini, then trained it using the same reinforcement learning approach as the 30B model. The full model has about 2.35B parameters including the audio encoder. The BF16 weights occupy 4.70 GB.

**[Inference code](https://github.com/studio-dots-ai/dots.scribe/blob/main/docs/MINI.md)** · **[Full results](https://github.com/studio-dots-ai/dots.scribe/blob/main/docs/MINI.md#results)** · **[Technical report](https://arxiv.org/pdf/2612.37240)**

## Benchmark overview

![Unified End-to-End Benchmark Overview with dots.scribe 30B and Mini across six meeting splits and NOTSOFAR-1](./benchmark_overview.png)

| Evaluation | Model | tcp@5s ↓ | DER@0.25s ↓ | SOR@0.6s ↑ |
| --- | --- | ---: | ---: | ---: |
| Six bilingual splits | dots.scribe 30B | **14.62%** | 6.28% | **84.57%** |
| Six bilingual splits | dots.scribe-mini | 15.23% | **6.26%** | 81.42% |
| NOTSOFAR-1 | dots.scribe 30B | **23.25%** | **5.43%** | 91.90% |
| NOTSOFAR-1 | dots.scribe-mini | 25.56% | 6.26% | **93.02%** |

Mini scores use **vLLM BF16 + XGrammar + AntiRep**. The six splits cover short and long meetings from AMI, AliMeeting and AISHELL-4 (2,359 clips). NOTSOFAR-1 covers 160 blind single-channel sessions. `tcp@5s` scores words in English and characters in Mandarin with a 5-second time constraint. Sustained overlap recall (SOR) counts overlap events lasting at least 600 ms with at least 50% coverage.

**DER scoring.** The six meeting splits use `final600`, which normalizes pauses within single-speaker spans at a 600 ms threshold. NOTSOFAR-1 uses the unmodified official reference. Both evaluations include overlapping speech and use a ±250 ms collar around reference boundaries.

## Offline vLLM inference

Both Mini entry points enable **XGrammar** for JSON structure and **AntiRep** for repetition control by default. No extra flags are needed.

Use a BF16-capable NVIDIA GPU, Python 3.12 and Git. Install vLLM 0.35.0 in its own environment. This command inserts Mini’s TM2S time markers automatically.

```bash
python3.12 -m venv .venv-mini-vllm
source .venv-mini-vllm/bin/activate
python -m pip install "dots.scribe[mini-vllm] @ git+https://github.com/studio-dots-ai/dots.scribe.git@eece12870cecc3bc68911c2dde66edd39a48ae8c"
VLLM_WORKER_MULTIPROC_METHOD=spawn python -m dots_scribe.mini_vllm meeting.wav --output transcript.json
```

**We recommend 20-minute segments.** The offline vLLM command reserves 22,000 output tokens for recordings up to 20 minutes. For recordings over 20 minutes and up to 40 minutes, it automatically expands the audio cache and raises the default output budget to 44,000 tokens. Dense dialogue or long stretches of silence can still cause repetition, early stopping or truncation. If this happens, retry with 20-minute segments.

## Local Transformers inference on CPU or CUDA

With Git and Python 3.12 installed, run the following in a separate environment. Both examples use the [GitHub commit](https://github.com/studio-dots-ai/dots.scribe/commit/eece12870cecc3bc68911c2dde66edd39a48ae8c). The first run downloads the weights. Audio stays on your machine.

```bash
python3.12 -m venv .venv-mini
source .venv-mini/bin/activate
python -m pip install "dots.scribe[mini] @ git+https://github.com/studio-dots-ai/dots.scribe.git@eece12870cecc3bc68911c2dde66edd39a48ae8c"
dots.scribe-mini meeting.wav --device cpu --output transcript.json
```

CPU inference uses FP32. Allow about 9.4 GB for the weights alone, plus memory for loading and decoding. For an NVIDIA GPU with BF16 support, use `--device cuda`. Local Transformers results may differ from the vLLM scores above.

## Download the weights

If you have an older local copy, download the weights from `main` again and pass `--model ./dots.scribe-mini` to use the updated directory.

`model.safetensors` SHA-256 · `519dff27b7201d603511f6ff4b0147b9ada6efac99f99fed66ba0f10db73cb82`

```bash
hf download dots-studio/dots.scribe-mini --revision main --local-dir ./dots.scribe-mini
```

## Input and output

The runtime inserts TM2S markers every two seconds. The output JSON contains `speaker_count` and `segments`. Each turn includes `speaker`, `start_s`, `end_s` and `text`. Speaker labels may drift in long meetings.

The 81,920-token context includes audio, time markers, prompt and output. The Transformers command defaults to 22,000 output tokens. In a separate test on 12 meetings lasting 31–40 minutes, all 12 generations finished and the speaker count matched the reference in 11 meetings. Practical duration depends on the recording, memory and decoding settings. This repository provides BF16 weights only. GGUF weights are not included.

## Mini, dots.scribe 30B, MOSS and Nemotron 3.5 Transcribe

![Transcription, diarization and overlap scores for all four models on bilingual meetings and NOTSOFAR-1](./benchmark_mini.png)

Across six bilingual meeting splits (2,359 clips), Mini averaged **14.88% cpWER/cpCER**, compared with 14.31% for [dots.scribe 30B](https://huggingface.co/dots-studio/dots.scribe), 15.62% for MOSS-Transcribe-Diarize and 29.10% for [Nemotron 3.5 Transcribe](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B). Mini had the lowest DER (**6.26%**) and the highest overlap F1 (**77.10%**).

On 160 blind single-channel NOTSOFAR-1 sessions, Mini had the highest sustained overlap recall (**93.02%**). Its cpWER was 24.67% and its DER was 6.26%. The 30B model had lower error rates on both measures, at 22.50% and 5.43%.

**Model settings** · The 30B scores come from the original head-to-head evaluation. We averaged the six rounded MOSS-Transcribe-Diarize scores in Table 2 of the technical report and used Table 3 for NOTSOFAR-1. Nemotron (`9d8cd6b7`) used untimed speaker turns for cpWER/cpCER and its built-in Sortformer for diarization and overlap. We score English by word and Mandarin by character.

## Citation

```bibtex
@misc{ma2026dotsscribetechnicalreport,
  title         = {dots.scribe Technical Report},
  author        = {Yufeng Ma and Jing Peng and Junfeng Tian and Da Zheng and Bohan Li and Hankun Wang and Shi Lian and Changtao Li and Chiyang Zeng and Yun Xing and Yun Tian and La Mi and Hongye Luan and Colin Zhang and Shuai Wang and Kai Yu},
  year          = {2026},
  eprint        = {2612.37240},
  archivePrefix = {arXiv},
  primaryClass  = {cs.SD},
  url           = {https://arxiv.org/pdf/2612.37240}
}
```

## Attribution

Dots Studio developed dots.scribe-mini based on [Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) for speaker-attributed transcription. The weights are licensed under the [Apache License 2.0](./LICENSE). See [attribution and modifications](./ATTRIBUTION.md).
