---
language:
- en
license: apache-2.0
pipeline_tag: automatic-speech-recognition
library_name: transformers
tags:
- automatic-speech-recognition
- speech-to-text
- audio
- speech
- english
- odesa
- qwen3-asr
- vllm
- open-asr-leaderboard
datasets:
- librispeech_asr
- speechcolab/gigaspeech
- kensho/spgispeech
- distil-whisper/ami
- facebook/voxpopuli
model-index:
- name: odesa-1-mini
  results:
  - task:
      type: automatic-speech-recognition
      name: Automatic Speech Recognition (English)
    dataset:
      name: HF Open ASR Leaderboard (Matched Public MAIN-7, 100% Full 75,544 Utterances)
      type: hf-audio/open-asr-leaderboard
    metrics:
    - name: MAIN-7 Average WER
      type: wer
      value: 4.947
    - name: ALL-9 Average WER
      type: wer
      value: 4.196
    - name: AA-PUB Average WER (Earnings22-AA + VoxPopuli-AA)
      type: wer
      value: 3.471
    - name: AMI-Cleaned WER
      type: wer
      value: 6.715
    - name: Earnings22-Cleaned-AA-chunked WER
      type: wer
      value: 5.491
    - name: GigaSpeech-Cleaned WER
      type: wer
      value: 6.514
    - name: SPGISpeech WER
      type: wer
      value: 1.857
    - name: URGENT24 WER
      type: wer
      value: 9.226
    - name: Voice Arena Monsoon (en-IN) WER
      type: wer
      value: 3.372
    - name: VoxPopuli-Cleaned-AA WER
      type: wer
      value: 1.451
    - name: LibriSpeech Test Clean WER
      type: wer
      value: 1.008
    - name: LibriSpeech Test Other WER
      type: wer
      value: 2.133
---

# Odesa-1 Mini (`SperoAI/odesa-1-mini`) — `#1` Commercial-Safe Standalone Open-Weight English STT on `MAIN-7`

**A 2-billion-parameter `Apache-2.0` model that fits on a laptop and beats ElevenLabs Scribe v2, AssemblyAI Universal-3.5 Pro, NVIDIA Nemotron-3.5-30B, and OpenAI gpt-transcribe.**

![Odesa-1 v2 vs. Frontier Speech-to-Text Labs](./figures/fig5_frontier_4metric_comparison.png)

**Odesa-1 Mini** (`2.04B` parameters, `3.8 GiB` BF16 weights) is a standalone, commercially permissive (**Apache-2.0**) English Speech-to-Text model built by **PatientDesk AI / Spero Voice Lab**.

Evaluated across **100% of all `75,544` official public English utterances (`165.35 hours`)** with zero subsampling and strict zero test leakage:
- **`4.947%` `MAIN-7` Average WER** — **`#1` commercially permissive standalone open-weight model on HF Open ASR `MAIN-7`** (beating `TheWhisper-large-v3-turbo` `4.960%`, `Musci-ASR-qwen-1019` `5.147%`, `SOV-Transcribe-1` `5.440%`, and `NVIDIA Nemotron-3.5-30B-FP8` `5.520%`)
- **Beats Major Closed Frontier APIs Outright:** **`-22.5%` fewer errors than OpenAI `gpt-transcribe` (`6.384%`)**, **`-14.7%` fewer errors than AssemblyAI `Universal-3.5 Pro` (`5.800%`)**, and **`-7.9%` fewer errors than ElevenLabs `Scribe v2` (`5.370%`)**
- **Blazing Fast & Tiny:** `3.8 GiB` BF16 weights (`583.6× RTFx` batched on `1× L40S`, transcribing 1 hour in `6.2 seconds`; hosted API at `$0.036/hr` — **1/6th the price of ElevenLabs**!)

---

## Odesa-1 Model Family

| Model | License | Parameters | `MAIN-7` WER ↓ | `ALL-9` WER ↓ | `AA-PUB` WER ↓ | Best For |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`odesa-1-pro`** | Hosted API | Flagship System | **`4.286%`** | **`3.622%`** | **`2.374%`** | Maximum accuracy on hard calls, noisy meetings, and domain entities (`$0.09/hr`) |
| **`odesa-1-fast`** | `Apache-2.0` | `26.6B` (`3.8B` active MoE) | `5.233%` | `4.531%` | **`3.221%`** | `#1` commercial-safe open-weight on `AA-PUB` (`Earnings22-AA` + `VoxPopuli-AA`) |
| **`odesa-1-mini`** *(this repo)* | `Apache-2.0` | **`2.04B`** | **`4.947%`** | **`4.196%`** | `3.471%` | `#1` commercial-safe standalone open-weight on `MAIN-7`; single-GPU & local/edge deployment |

---

## Official Public Benchmark Results (`100%` Full Splits, Zero Subsampling)

![English Word Error Rate Across 7 Public Benchmarks (MAIN-7)](./figures/fig1_main7_leaderboard.png)

Evaluated across 100% of all 9 public English test splits (`75,544` utterances, `165.35 hours`) with the official `huggingface/open_asr_leaderboard` English text normalizer. Strict zero-test-set leakage: zero benchmark audio or transcripts were used during training or distillation.

| Benchmark Split | Utterances | **`odesa-1-mini` (`2.04B`)** | `TheWhisper-v3-turbo` (`0.81B`) | `Musci-ASR-1019` (`2.04B`) | `ElevenLabs Scribe v2` (API) | `SOV-Transcribe-1` (`26.6B`) | `Nemotron-3.5-30B` (`34B`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **AMI-Cleaned** | `7,805` | **`6.715%`** | `7.01%` | `6.53%` | `8.20%` | `8.17%` | `8.05%` |
| **Earnings22-Cleaned-AA** | `6 calls (341)` | `5.491%` | `5.09%` | `5.83%` | `4.80%` | `5.40%` | `5.18%` |
| **GigaSpeech-Cleaned** | `18,768` | **`6.514%`** | `7.37%` | `6.41%` | `7.64%` | `7.16%` | `7.21%` |
| **SPGISpeech** | `39,341` | `1.857%` | `1.66%` | `1.86%` | `3.02%` | `2.40%` | `1.90%` |
| **URGENT24** | `1,000` | `9.226%` | `8.62%` | `10.49%` | `9.20%` | `10.54%` | `10.85%` |
| **Monsoon (en-IN)** | `2,102` | `3.372%` | `3.31%` | `3.44%` | `3.32%` | `2.95%` | `3.68%` |
| **VoxPopuli-Cleaned-AA** | `628` | `1.451%` | `1.66%` | `1.47%` | `1.41%` | `1.46%` | `1.77%` |
| **Matched `MAIN-7` Avg ↓** | **`69,985`** | **`4.947%`** | `4.960%` | `5.147%` | `5.370%` | `5.440%` | `5.520%` |
| **LibriSpeech Clean** | `2,620` | `1.008%` | — | `1.01%` | — | `1.36%` | — |
| **LibriSpeech Other** | `2,939` | `2.133%` | — | `2.14%` | — | `3.03%` | — |
| **Full `ALL-9` Avg ↓** | **`75,544`** | **`4.196%`** | — | `4.336%` | — | `4.903%` | — |
| **`AA-PUB` Avg ↓** | `634` | `3.471%` | `3.375%` | `3.650%` | `3.105%` | `3.430%` | `3.475%` |

---

## Quickstart

### 1. Serve with vLLM (Recommended — OpenAI-Compatible API)

`odesa-1-mini` uses the standard `Qwen3ASRForConditionalGeneration` architecture and runs out of the box in `vLLM` (zero custom plugins required):

```bash
vllm serve SperoAI/odesa-1-mini \
  --served-model-name odesa-1-mini \
  --dtype bfloat16 \
  --max-model-len 4096 \
  --enable-prefix-caching \
  --async-scheduling \
  --port 8000
```

Transcribe any audio file via the standard OpenAI `/v1/audio/transcriptions` endpoint:

```bash
curl http://localhost:8000/v1/audio/transcriptions \
  -F file=@sample.wav \
  -F model=odesa-1-mini \
  -F language=en \
  -F temperature=0.0
```

### 2. Inference Speed & Memory Footprint

- **Model size:** `2.04B` parameters (`3.8 GiB` BF16 safetensors; `~10.8 GiB` total VRAM in vLLM FP8 with KV cache)
- **Batched throughput:** **`583.6× RTFx`** on `1× NVIDIA L40S` (FP8 + CUDA graphs), transcribing 1 hour of English audio in **`~6.2 seconds`**
- **Single-clip latency (`c=1` p50):** **`~105–140 ms`** on `1× RTX PRO 6000 Blackwell` (`~255 ms` on `1× L40S`)

---

## Hosted API & Live Streaming

Try all three Odesa-1 models (including flagship **`odesa-1-pro`** at `4.286%` `MAIN-7` / `2.374%` `AA-PUB` and real-time `~24 ms` WebSocket streaming) with zero data retention at **[spero.patientdesk.ai](https://spero.patientdesk.ai)**.

## License & Limitations

- **License:** `Apache-2.0` (100% commercial-safe; zero `CC-BY-NC` datasets or components).
- **Language:** English speech recognition only.
- **Data Governance:** Trained exclusively on commercially permissive audio corpora with strict test-set decontamination.

## Citation

```bibtex
@misc{odesa1_2026,
  title  = {Odesa-1: High-Accuracy English Speech-to-Text for Real-World Conversations},
  author = {PatientDesk AI and Spero Voice Lab},
  year   = {2026},
  url    = {https://spero.patientdesk.ai/blog/odesa}
}
```
