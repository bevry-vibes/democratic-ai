---
license: apache-2.0
library_name: transformers
pipeline_tag: automatic-speech-recognition
base_model: CohereLabs/cohere-transcribe-2.0-nano
language:
- en
- es
- fr
- de
- it
- pt
- pl
- zh
- ja
- ko
- ar
- vi
datasets:
- google/fleurs
- hf-audio/open-asr-leaderboard
- amaai-lab/DisfluencySpeech
- VoiceArena/Dictation_Dataset
- VoiceArena/Entity_ASR_Dataset
tags:
- coreml
- apple-silicon
- neural-engine
- ios
- macos
- android
- keyboard-extension
- swift
- multilingual
- speech-to-text
- automatic-speech-recognition
- disfluency-removal
- quantization
- safetensors
- cohere-asr
metrics:
- wer
- cer
model-index:
- name: Kirinki-Global
  results:
  - task:
      type: automatic-speech-recognition
      name: Automatic Speech Recognition
    dataset:
      name: FLEURS 12-language average
      type: google/fleurs
      split: test
    metrics:
    - type: wer
      value: 5.39
      name: FLEURS 12-language average
  - task:
      type: automatic-speech-recognition
      name: Automatic Speech Recognition
    dataset:
      name: Open ASR English average (with LibriSpeech)
      type: hf-audio/open-asr-leaderboard
      split: test
    metrics:
    - type: wer
      value: 4.96
      name: Open ASR English average (with LibriSpeech)
  - task:
      type: automatic-speech-recognition
      name: Automatic Speech Recognition
    dataset:
      name: Open ASR Leaderboard v1.18 English average
      type: hf-audio/open-asr-leaderboard
      split: test
    metrics:
    - type: wer
      value: 6.27
      name: Open ASR Leaderboard v1.18 English average
  - task:
      type: automatic-speech-recognition
      name: Automatic Speech Recognition
    dataset:
      name: DisfluencySpeech (Clean mode)
      type: amaai-lab/DisfluencySpeech
      split: test
    metrics:
    - type: wer
      value: 9.10
      name: DisfluencySpeech (Clean mode)
  - task:
      type: automatic-speech-recognition
      name: Automatic Speech Recognition
    dataset:
      name: VoiceArena Dictation (with number formatter)
      type: VoiceArena/Dictation_Dataset
      split: test
    metrics:
    - type: wer
      value: 8.50
      name: VoiceArena Dictation (with number formatter)
  - task:
      type: automatic-speech-recognition
      name: Automatic Speech Recognition
    dataset:
      name: VoiceArena Entity ASR
      type: VoiceArena/Entity_ASR_Dataset
      split: test
    metrics:
    - type: wer
      value: 14.56
      name: VoiceArena Entity ASR
---

![Kirinki-Global: 135 MB 12-language on-device speech recognition by Feanor Labs](assets/kirinki_global_banner.png)

# Kirinki-Global

**Kirinki-Global** is a **135 MB**, Apache-2.0 on-device speech-to-text model for iPhone, iPad, Android, Mac, and Python (`transformers`), built by [Feanor Labs](https://huggingface.co/FeanorLabs) for [Auri](https://auri.ai). It transcribes **12 languages** (English, Spanish, French, German, Italian, Portuguese, Polish, Chinese, Japanese, Korean, Arabic, and Vietnamese) with automatic language detection, removes spoken fillers ("um", "uh", and word stutters) in a single pass, runs at **104× real time** on iPhone 15 Pro (`128×` on M3 Pro Mac, `29×` on Pixel 11), and stays at **56 MB peak RAM** in an iOS keyboard (`33 MB` dirty RAM on Android).

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-0F766E?style=flat-square)](LICENSE)
[![Core ML 135 MB](https://img.shields.io/badge/Core%20ML-135%20MB%20ZIP-0D9488?style=flat-square)](#quickstart)
[![12 Languages 5.39% FLEURS](https://img.shields.io/badge/12%20Languages-5.39%25%20FLEURS-1E293B?style=flat-square)](#accuracy-in-12-languages-fleurs)
[![Swift, Android & Python SDK](https://img.shields.io/badge/SDK-Swift%20%7C%20Android%20%7C%20Python-4F46E5?style=flat-square)](https://github.com/Feanor-Labs/kirinki)

## At a Glance

| Spec | Kirinki-Global |
| :--- | :--- |
| **Download size** | **135 MB** Core ML ZIP (`142 MB` unpacked) · **133 MB** Android/portable ZIP (`139 MB` unpacked) · `887 MB` FP16 Safetensors for `transformers` |
| **Languages** | 12: English, Spanish, French, German, Italian, Portuguese, Polish, Chinese, Japanese, Korean, Arabic, Vietnamese (auto-detect) |
| **12-language accuracy** | **5.39%** average error on FLEURS (`0` empty transcripts across `8,897` clips) |
| **English accuracy** | **4.96%** WER on Open ASR with LibriSpeech (matching `2.51 GB` Parakeet v3 at `4.94%`, beating `3.09 GB` Whisper large-v3 at `6.04%`) · **6.27%** on Open ASR `v1.18` (beating Parakeet v3 at `6.38%` and Whisper large-v3 at `7.84%`) |
| **Dictation cleanup** | **9.10%** WER on DisfluencySpeech (`93%` of fillers removed in one pass, no separate editor or LLM) |
| **Speed & peak RAM** | **128×** M3 Pro Mac · **104×** iPhone 15 Pro app (`56 MB` iOS keyboard) · **29×** Pixel 11 (`33 MB` dirty RAM keyboard, `80 MB` app) |
| **License & SDK** | **Apache-2.0** (commercial use) · Native SwiftPM, Android (Kotlin / `525 KB` C++20 lib), and Python SDK at [`Feanor-Labs/kirinki`](https://github.com/Feanor-Labs/kirinki) |

![Size vs English Accuracy on the Open ASR Suite with LibriSpeech](assets/pareto_size_vs_accuracy.png)

## When to Choose Kirinki-Global

| What you are building | Recommended Kirinki model | Why |
| :--- | :--- | :--- |
| Multilingual iOS, Android, or macOS app under `150 MB` (including CJK, Arabic, Vietnamese) | **Kirinki-Global (`135 MB` Core ML / `133 MB` Android)** | Covers 12 global languages in one Apache-2.0 download (`5.39%` FLEURS avg): `14×` smaller than Qwen3-ASR-0.6B, `18×` smaller than Parakeet v3, and `23×` smaller than Whisper large-v3. |
| Mobile keyboard extension or 4 GB phone (`iPhone 11 Pro` / Android IME) | **Kirinki-Global (`135 MB` / `133 MB`)** | Stays at `56 MB` peak RAM (`34×`) in an iOS keyboard, `33 MB` dirty RAM (`29×`) in an Android keyboard, and `77 MB` (`17×`) on 4 GB A13 iPhones. |
| Clean voice dictation without "um", "uh", or stutters | **Kirinki-Global Clean mode (`135 MB`)** | Strips `93%` of spoken fillers in one pass (`9.10%` WER), beating Whisper large-v3 (`10.02%`), Whisper large-v3-turbo (`10.21%`), and Parakeet v3 (`16.57%`) with no separate editor or LLM. |
| Smallest English-only app, ONNX Runtime, or browser WASM | **[Kirinki-110M + Edit-14M](https://huggingface.co/FeanorLabs/Kirinki-110M) (`74 MB`)** | English-only sibling: `500×` real time on Apple Silicon (`81×` on Pixel 11), `27 MB` app RAM, ships Core ML, Android, INT8 ONNX, and WebAssembly. |

## Quickstart

### 1. Swift Package (iOS, iOS Keyboard Extensions & macOS)

Add [`https://github.com/Feanor-Labs/kirinki`](https://github.com/Feanor-Labs/kirinki) in Xcode or `Package.swift`, then transcribe in a few lines:

```swift
import Kirinki

// Main app: automatically uses Neural Engine on A14+/M-series and CPU on A13
let asr = try await KirinkiGlobalTranscriber.load(
    bundleURL: globalBundleURL,
    profile: .mainAppAutomatic
)
let result = try asr.transcribe(wavURL: audioURL, language: nil, mode: .clean)
print(result.text)

// iOS keyboard extension: resident 5-second CPU profile (56 MB peak RAM)
let keyboardASR = try KirinkiGlobalTranscriber(
    bundleURL: globalBundleURL,
    profile: .keyboardResident5s
)
let kbResult = try keyboardASR.transcribe(samples: pcm16kSamples, language: nil, mode: .clean)
```

### 2. Android (Kotlin / Gradle)

Add `implementation("ai.feanorlabs:kirinki-android:0.2.0")` (`525 KB` native `arm64-v8a` library from [`Feanor-Labs/kirinki`](https://github.com/Feanor-Labs/kirinki)):

```kotlin
import ai.feanorlabs.kirinki.*

val kbin = KirinkiAndroid.ensureModelDownloaded(applicationContext, KirinkiModel.GLOBAL)
KirinkiGlobalTranscriber(kbin, KirinkiRuntimeConfig.keyboardResident5s()).use { asr ->
    val result = asr.transcribe(pcm16 = pcm16kSamples, language = null, mode = TranscriptMode.CLEAN)
    println(result.text)
}
```

### 3. Python CLI & Core ML SDK (macOS Apple Silicon)

Install the lightweight Core ML package (no PyTorch required):

```bash
pip install "kirinki[coreml] @ git+https://github.com/Feanor-Labs/kirinki.git"
kirinki transcribe sample.wav --model global --language auto --mode clean
```

### 4. Python with Hugging Face `transformers` (CUDA, MPS, or CPU)

Requires `transformers >= 5.27.0` (`pip install "transformers[torch,audio]>=5.27.0" soundfile`):

```python
import soundfile as sf
import torch
from transformers import AutoModelForSpeechSeq2Seq, AutoProcessor

model_id = "FeanorLabs/Kirinki-Global"
device = "cuda" if torch.cuda.is_available() else ("mps" if torch.backends.mps.is_available() else "cpu")
dtype = torch.float16 if device != "cpu" else torch.float32

processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForSpeechSeq2Seq.from_pretrained(model_id, dtype=dtype).to(device).eval()

audio, sr = sf.read("sample_16k.wav", dtype="float32")
assert sr == 16000, "Resample audio to 16 kHz mono"

# language: None (auto-detect) or en, es, fr, de, it, pt, pl, zh, ja, ko, ar, vi
# transcript_mode: "clean" (drops fillers) or "verbatim" (keeps every word)
inputs = processor.apply_transcription_request(
    audio=[audio],
    language=None,
    transcript_mode="clean",
    sampling_rate=16000,
    return_tensors="pt",
)
audio_chunk_index = inputs.pop("audio_chunk_index", None)
inputs = {k: (v.to(device=device, dtype=dtype) if v.is_floating_point() else v.to(device)) for k, v in inputs.items()}

with torch.inference_mode():
    pred_ids = model.generate(**inputs, max_new_tokens=256, do_sample=False)

print(processor.decode(pred_ids, skip_special_tokens=True, audio_chunk_index=audio_chunk_index)[0])
```

### 5. Direct Bundle Downloads (Core ML & Android/Portable)

```bash
# Core ML bundle (135 MB ZIP, iOS / macOS)
hf download FeanorLabs/Kirinki-Global coreml/kirinki-global-v1-badcb260076e723a.zip config.json --local-dir .
echo "badcb260076e723a58c4e72f22c154459ff66406c8f55ce33a70bf4373e16b75  coreml/kirinki-global-v1-badcb260076e723a.zip" | shasum -a 256 --check
unzip -q coreml/kirinki-global-v1-badcb260076e723a.zip -d KirinkiGlobalBundle

# Android / Portable bundle (133 MB ZIP -> 139 MB kirinki-global-v1.kbin, C++20 / ARM64 NEON)
hf download FeanorLabs/Kirinki-Global portable/kirinki-global-v1.zip --local-dir .
echo "ac0e9efac7337aac28cd6973a9b3bb8741a36a7e578417e9153ed451063d39e9  portable/kirinki-global-v1.zip" | shasum -a 256 --check
unzip -q portable/kirinki-global-v1.zip -d KirinkiGlobalPortable
```

## Accuracy in 12 Languages (FLEURS)

![12-Language Speech Recognition Accuracy on FLEURS test](assets/fleurs_12_languages_grid.png)

Across all `8,897` FLEURS test clips (`0` empty transcripts), Kirinki-Global averages **`5.39%`** error at `135 MB`. It outperforms `1.88 GB` Qwen3-ASR-0.6B (`8.61%`), `1.02 GB` Rumble-2-Flash (`6.18%`), and every single-language Moonshine model across all 7 overlapping languages, while matching or beating `2.51 GB` Parakeet v3 across shared European languages and adding Chinese, Japanese, Korean, Arabic, and Vietnamese.

| Language | Kirinki-Global (135 MB) | Cohere Nano, base (887 MB) | Granite 5.0 (946 MB) | Rumble-2-Flash (1.02 GB) | Qwen3-ASR-0.6B (1.88 GB) | Parakeet v3 (2.51 GB) | Whisper large-v3 (3.09 GB) | Moonshine (1 lang)² |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| English | 4.80% | **3.95%** | 4.60% | 4.67% | 4.11% | 4.84% | **3.95%** | — |
| Spanish | 3.15% | 2.68% | 3.99% | 3.22% | 4.35% | 3.43% | **2.53%** | 4.89% |
| French | 5.93% | **4.31%** | 6.01% | 5.88% | 6.97% | 4.81% | 5.01% | — |
| German | 4.92% | **3.68%** | 4.98% | 5.29% | 6.43% | 5.01% | 3.77% | 7.19% |
| Italian | 2.44% | **1.73%** | 3.33% | 2.72% | 4.98% | 2.75% | 2.09% | — |
| Portuguese | 4.36% | 3.55% | 6.42% | 4.13% | 5.91% | 4.60% | **3.37%** | — |
| Polish | 7.85% | 5.44% | — | 7.04% | 24.44% | 7.14% | **4.49%** | — |
| Chinese (CER) | 10.40% | 8.83% | — | 9.02% | 7.73% | — | **7.61%** | 12.50% |
| Japanese (CER) | 5.01% | **4.17%** | 5.00% | 7.65% | 8.50% | — | 4.61% | 7.99% |
| Korean (CER) | 2.70% | **2.67%** | — | 3.47% | 3.28% | — | 2.69% | 8.90% |
| Arabic | 6.07% | **4.35%** | — | 14.20% | 17.99% | — | 9.50% | 12.56% |
| Vietnamese | 7.05% | **5.54%** | — | 6.89% | 8.68% | — | 8.17% | 10.98% |
| **12-Language Avg¹** | 5.39% | **4.24%** | — | 6.18% | 8.61% | — | 4.82% | — |

¹ Error rate in %, lower is better (WER; CER for Chinese, Japanese, and Korean). Bold marks the lowest error in each row. We scored Kirinki-Global across all 8,897 FLEURS test clips with automatic language detection (`5.38%` with explicit language tags; `6.12%` under strict diacritic-preserving scoring). Peer scores come from Cohere's and Moonshine's model cards; re-scoring Cohere Nano through our evaluator gives `4.42%` vs. `4.24%` on its card, so our scorer is slightly stricter.
² Moonshine ships separate single-language models (`122 MB` for Spanish, German, and Japanese; `72 MB` for Korean; `32 MB` for Arabic, Vietnamese, and Chinese).

## English Accuracy (Open ASR Leaderboard)

![English Accuracy on the Open ASR Leaderboard v1.18](assets/english_open_asr.png)

On the current **Open ASR Leaderboard (`v1.18`)**, Kirinki-Global averages **`6.27%` WER** across `69,884` clips spanning 7 public English benchmarks (AMI, Earnings-22, GigaSpeech, SPGISpeech, URGENT 2024 Noisy, Voice Arena Monsoon, and VoxPopuli). At `135 MB`, it outperforms `Parakeet TDT 0.6B v3`, `Qwen3-ASR-0.6B`, `Granite 5.0 470M`, `Whisper large-v3`, and `Whisper large-v3-turbo`. Raw per-dataset JSON logs live in [`Feanor-Labs/kirinki`](https://github.com/Feanor-Labs/kirinki/tree/main/benchmarks/results), and official Open ASR Leaderboard verification is open in [PR #371](https://github.com/huggingface/open_asr_leaderboard/pull/371).

| Model | Size | Languages | License | Avg WER |
| :--- | :---: | :---: | :---: | :---: |
| Cohere Transcribe 2.0 Nano (base) | 887 MB | 14 | Apache-2.0 | **5.22%**³ |
| Rumble-2-Flash | 1.02 GB | Multilingual | Apache-2.0 | 6.08% |
| **Kirinki-Global** | **135 MB** | **12** | **Apache-2.0** | 6.27% |
| Parakeet TDT 0.6B v3 | 2.51 GB | 25 European | CC BY 4.0 | 6.38% |
| Qwen3-ASR-0.6B | 1.88 GB | 52 | Apache-2.0 | 6.60% |
| Granite 5.0 470M | 946 MB | 7 | Apache-2.0 | 6.84% |
| Whisper large-v3 | 3.09 GB | 99 | MIT | 7.84% |
| Whisper large-v3-turbo | 1.62 GB | 99 | MIT | 8.39% |
| Kirinki-110M + Edit-14M | 74 MB | 1 (English) | CC BY 4.0 / Apache-2.0 | 8.68% |

³ `5.57%` when evaluated under the same uniform verbatim settings as Kirinki-Global (`5.22%` on Cohere's model card).

<details>
<summary>Per-benchmark Open ASR v1.18 breakdown (7 English datasets)</summary>

| Benchmark | Clips | Kirinki-Global (135 MB) | Parakeet v3 (2.51 GB) | Qwen3-ASR-0.6B (1.88 GB) | Whisper large-v3 (3.09 GB) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| VoxPopuli | 628 | **2.01%** | 3.04% | 2.90% | 4.53% |
| Voice Arena Monsoon | 2,102 | **3.52%** | 3.96% | 4.23% | 3.95% |
| SPGISpeech | 39,341 | 3.59% | 3.56% | 2.74% | **2.71%** |
| Earnings-22 | 5,919 | 6.23% | **5.81%** | 7.83% | 7.99% |
| GigaSpeech | 18,901 | 8.28% | 7.75% | **7.62%** | 8.35% |
| AMI | 1,993 | **8.61%** | 9.01% | 9.33% | 13.63% |
| URGENT 2024 Noisy | 1,000 | 11.65% | **11.50%** | 11.56% | 13.73% |
| **Average** | **69,884** | **6.27%** | 6.38% | 6.60% | 7.84% |

</details>

<details>
<summary>Open ASR suite with LibriSpeech (4.96% avg) and compact English-only models</summary>

Compact English-only models such as Fluid Speech Mini, Bark 3.0, and Moonshine v2 report averages on the 7-benchmark Open ASR suite that includes LibriSpeech (LibriSpeech Clean, LibriSpeech Other, AMI, Earnings-22, GigaSpeech, SPGISpeech, and VoxPopuli). Kirinki-Global scores **`4.96%`** (`LibriSpeech Clean 1.96%`, `LibriSpeech Other 4.03%`), matching `2.51 GB` Parakeet v3 (`4.94%`) and non-commercial `163 MB` Bark 3.0 (`4.94%`), and beating `3.09 GB` Whisper large-v3 (`6.04%`).

| Model | Size | Languages | License | Avg WER |
| :--- | :---: | :---: | :---: | :---: |
| Cohere Transcribe 2.0 Nano (base) | 887 MB | 14 | Apache-2.0 | **4.54%** |
| Fluid Speech Mini | 253 MB | 1 (English) | Apache-2.0 | 4.62% |
| Bark 3.0 | 163 MB | 1 (English) | CC-BY-NC-4.0 | 4.94% |
| Parakeet TDT 0.6B v3 | 2.51 GB | 25 European | CC BY 4.0 | 4.94% |
| **Kirinki-Global** | **135 MB** | **12** | **Apache-2.0** | 4.96% |
| Whisper large-v3 | 3.09 GB | 99 | MIT | 6.04% |
| Whisper large-v3-turbo | 1.62 GB | 99 | MIT | 6.58% |
| Kirinki-110M + Edit-14M | 74 MB | 1 (English) | CC BY 4.0 / Apache-2.0 | 6.72% |
| Moonshine v2 Medium⁴ | 269 MB | 1 (English) | MIT | 7.18% |
| Moonshine v2 Small⁴ | 143 MB | 1 (English) | MIT | 8.42% |
| Moonshine v2 Tiny⁴ | 45 MB | 1 (English) | MIT | 12.85% |

⁴ Moonshine v2 scores come from its official model cards on older uncleaned transcripts and are not directly comparable to the cleaned splits above.

</details>

## Clean Mode and Dictation Accuracy

![Removing Fillers While Transcribing on DisfluencySpeech](assets/clean_mode_disfluencyspeech.png)

One prompt switch toggles **Clean** mode (strips "um", "uh", "you know", "I mean", and immediate word stutters while transcribing) and **Verbatim** mode (keeps every spoken word). On **DisfluencySpeech** (`250` conversational clips, strict scoring where leftover fillers count as errors), Kirinki-Global Clean mode removes **`93%` of spoken fillers** for **`9.10%` WER**, beating Whisper large-v3, Whisper large-v3-turbo, Parakeet v3, and our two-model English stack. In Verbatim mode, it scores **`2.82%` WER** against the word-for-word transcript.

| Model | Size | WER vs. human-cleaned transcript |
| :--- | :---: | :---: |
| Cohere Transcribe 2.0 Nano, Clean mode | 887 MB | **8.69%** |
| **Kirinki-Global, Clean mode** | **135 MB** | 9.10% |
| Whisper large-v3 | 3.09 GB | 10.02% |
| Kirinki-110M + Edit-14M (English-only) | 74 MB | 10.08% |
| Whisper large-v3-turbo | 1.62 GB | 10.21% |
| Distil-Whisper large-v3.5 | 1.51 GB | 11.29% |
| Parakeet TDT 0.6B v3 | 2.51 GB | 16.57% |

On **VoiceArena Dictation** (`151` real dictated messages), Kirinki-Global Clean mode plus the SDK's deterministic English number formatter (`OfflineITNFormatter`) scores **`8.50%` WER**, on par with English-only `Kirinki-110M + Edit-14M` (`8.69%`) while supporting 11 more languages. On **VoiceArena Entity ASR** (`931` clips with names, numbers, and codes across 7 English accents), it scores **`14.56%` WER** vs. `19.62%` for `Kirinki-110M` (`-25.8%` relative error across all 7 accents).

<details>
<summary>VoiceArena Entity ASR breakdown across 7 English accents (931 clips)</summary>

| Accent | Kirinki-Global (135 MB) | Kirinki-110M (74 MB) |
| :--- | :---: | :---: |
| US | **12.31%** | 16.41% |
| Filipino | **13.64%** | 18.69% |
| Portuguese | **14.00%** | 18.90% |
| Indian | **14.10%** | 19.70% |
| Mexican | **15.16%** | 20.66% |
| East African | **15.84%** | 20.21% |
| Nigerian | **16.85%** | 22.73% |
| **7-Accent Average** | **14.56%** | 19.62% |

</details>

### Unedited Clean Mode Examples

| Verbatim | Clean |
| :--- | :--- |
| "uh uh uh, well, not that much. Just, uh, I mean, I wasn't a great asset to them or anything." | "well, not that much. Just, I wasn't a great asset to them or anything." |
| "That's right, you know, that's it. It's it's amazing, and and when you stop and look at it, I mean, the judges, the they're all former lawyers." | "That's right. That's it. It's amazing. And when you stop and look at it, the judges, the they're all former lawyers." |
| "Hi, I'm, I'm returning the modem, the router, and the power cords for account eight, eight two oh one four. Can I just drop them at the Elm Street store?" | "Hi, I'm returning the modem, the router, and the power cords for account eight, 82014. Can I just drop them at the Elm Street store?" *(with SDK number formatter)* |

## On-Device Speed and Memory (Apple Silicon & Android)

![Apple Silicon Speed and Core ML Memory Usage](assets/apple_silicon_speed_and_ram.png)

| Device | Runs on | Speed | Peak RAM |
| :--- | :--- | :---: | :---: |
| **Mac M3 Pro** | Neural Engine | 128× real time | 53 MB app (267 MB total) |
| **iPhone 15 Pro, main app** | Neural Engine | 104× real time | 312 MB |
| **iPhone 15 Pro, keyboard extension** | CPU, 5-second chunks | 34× real time | 56 MB |
| **iPhone 11 Pro (4 GB A13)** | CPU (auto-selected) | 17× real time | 77 MB |
| **Google Pixel 11 (Tensor G6, Android 17), main app** | ARM64 NEON CPU | 29× under load (33× clean) | 80 MB dirty RAM |
| **Google Pixel 11 (Tensor G6, Android 17), keyboard** | ARM64 NEON CPU, 5-second chunks | 29× real time | 33 MB dirty RAM |

The Swift SDK picks Neural Engine or CPU automatically (routing A13 devices to CPU so peak RAM stays at `77 MB`). In iOS keyboard extensions, use `.keyboardResident5s` (`56 MB` peak RAM across repeated dictations). On Android, the `525 KB` native C++20/NEON library memory-maps `kirinki-global-v1.kbin` (`139 MB` read-only file cache, bit-exact weights vs. Core ML) so only `33 MB` (5 s keyboard) or `80 MB` (main app) counts as dirty RAM. On Mac M3 Pro, Kirinki-Global uses `267 MB` total Core ML memory (`53 MB` app + `214 MB` Neural Engine), vs. `311 MB` for English-only Fluid Speech Mini, `559 MB` for Parakeet v3, `772 MB` for 8-bit Cohere Nano, and `2.7 GB` for Whisper large-v3 and large-v3-turbo.

## How It Works and Bundle Files

Kirinki-Global is derived from `CohereLabs/cohere-transcribe-2.0-nano` (`887 MB` FP16) and compressed into a `135 MB` Core ML archive with unused timestamp heads removed. Its tied input/output token embedding is stored once inside the decoder weights and reconstructed on first launch (`28 ms` on iPhone 15 Pro) as a `6.3 MB` read-only memory-mapped file, saving `6.2 MB` in the download.

| File | Unpacked Size | Role |
| :--- | :---: | :--- |
| `CohereEncoder1.mlmodelc` | 53.9 MB | Audio subsampler and first 12 Conformer encoder layers |
| `CohereEncoder2.mlmodelc` | 57.3 MB | Final 12 Conformer encoder layers (5 s and 15 s input shapes) |
| `CohereDecoderStep.mlmodelc` | 28.8 MB | 4-layer KV-cache decoder and tied 3-bit output head |
| `tokenizer.json` | 1.8 MB | 16,384-token multilingual vocabulary |
| `embed_lut3_recipe.json` | 0.5 KB | Byte ranges to reconstruct the 6.3 MB memory-mapped token embedding on install |

## Training and Quantization Recipe

<details>
<summary>Expand training data, distillation, and mixed 2/3/4-bit quantization details</summary>

- **Training data:** Quantization-aware fine-tuning across `3,800.8` audio-hours of permissive public speech in 12 languages (Common Voice, FLEURS train, Multilingual LibriSpeech, VoxPopuli, AISHELL-1, WenetSpeech, ReazonSpeech, Zeroth-Korean, VIVOS, and MASC) with dynamic room/noise augmentation and speaker-balanced sampling.
- **Distillation objective:** Joint ground-truth cross-entropy and online temperature-scaled KL distillation against the frozen FP16 `CohereLabs/cohere-transcribe-2.0-nano` base model, jointly conditioned on Verbatim and Clean prompt tokens with BatchNorm running statistics frozen.
- **Mixed 2/3/4-bit palettization (`group_size = 16`):** Straight-Through Estimator per-group Lloyd-Max lookup tables across all `337` quantized tensors (`0.0` max export diff between PyTorch and Core ML): 2-bit on `133` of `144` encoder feed-forward matrices, 3-bit on the `11` most sensitive encoder feed-forward matrices, all attention and pointwise convolutions, the 4-layer decoder, and the tied token embedding, 4-bit on the audio subsampler, and FP16 on depthwise convolutions, norms, and biases.
- **Open weights parity:** `model.safetensors` (`887 MB`) stores the exact quantized centroids in FP16 for direct evaluation and inference in `transformers >= 5.27.0`.

</details>

## Limitations

- **12 supported languages:** Trained for `en, es, fr, de, it, pt, pl, zh, ja, ko, ar, vi`. Dutch and Greek tokens remain in the inherited vocabulary but were excluded from training (`nl` `6.64%`, `el` `14.35%`).
- **Polish and Chinese relative to larger checkpoints:** `7.85%` WER on Polish and `10.40%` CER on Chinese trail `3.09 GB` Whisper large-v3 (`4.49%` / `7.61%`), though both remain well ahead of `Qwen3-ASR-0.6B` on Polish (`24.44%`) and `Moonshine` on Chinese (`12.50%`).
- **Heavy background noise:** Scores `11.65%` WER on `URGENT 2024 Noisy` (on par with `Parakeet v3` at `11.50%` and ahead of `Whisper large-v3` at `13.73%`), compared to `5.06%` on `URGENT 2024 Clean`.
- **Clean mode scope and English number formatting:** Clean mode removes fillers ("um", "uh", "you know", "I mean") and immediate word repetitions, not multi-word self-corrections ("build 4.2, wait, no, 4.3"). The SDK's deterministic number formatter currently targets English.
- **Long monologues in keyboard mode:** The 5-second keyboard profile keeps RAM at `56 MB` for short dictation turns (under 10 s); use the 15-second main-app profile for longer continuous recordings.

## License, Attribution, and Citation

Released by **Feanor Labs** under the **Apache License 2.0**, derived from [`CohereLabs/cohere-transcribe-2.0-nano`](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) (`Apache-2.0`). See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

```bibtex
@misc{feanorlabs2026kirinkiglobal,
  title        = {Kirinki-Global: A 135 MB On-Device 12-Language Speech Recognition and Dictation Model for Apple Silicon},
  author       = {Feanor Labs},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/FeanorLabs/Kirinki-Global}},
  note         = {Apache-2.0 quantized derivative of CohereLabs/cohere-transcribe-2.0-nano}
}
```
