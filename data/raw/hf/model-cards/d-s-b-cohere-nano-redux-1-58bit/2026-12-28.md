---
license: apache-2.0
base_model: CohereLabs/cohere-transcribe-2.0-nano
language:
  - en
  - es
  - fr
  - de
  - it
  - pt
  - nl
  - pl
  - el
  - zh
  - ja
  - ko
  - vi
  - ar
tags:
  - automatic-speech-recognition
  - asr
  - stt
  - ternary
  - 1.58-bit
  - quantized
  - on-device
  - arm-neon
---

# Cohere-Nano-Redux: 1.58-Bit Ternary Multilingual STT Engine

A complete technical specification of our **100% offline, 14-language Speech-to-Text (STT)** system built by distilling [`CohereLabs/cohere-transcribe-2.0-nano`](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) (~450M params, Apache 2.0) into **1.58-bit ternary weights (`T2B128`, `{-1, 0, +1}`)** and executing it via a **119 KB zero-dependency C11 / ARM NEON inference engine** with built-in macOS live microphone and realtime streaming support.

---

## 1. Executive Summary

| Metric | Upstream BF16 | Exported Q4 ONNX | **Cohere-Nano-Redux (1.58-bit C11)** |
|---|---:|---:|---:|
| **Model Weights Size** | ~884 MB | 244.3 MB | **`167.07 MiB`** (`175,184,448 B`) |
| **Runtime Binary Size** | ~1.5 GB (PyTorch) | ~40 MB (ONNX Runtime) | **`119 KB`** (pure C11 binary, zero deps) |
| **Total On-Device Footprint** | ~2.4 GB | ~284 MB | **`167.2 MiB`** |
| **Model Load Time (Mac)** | ~2–4 s | ~400 ms | **`4.5–11 ms`** (`mmap()` zero-copy) |
| **10.02s Audio Latency (Mac CPU)** | — | `640 ms` (`15.8× RT`) | **`349–394 ms` (`25.4–28.7× RT`)** |
| **Peak Ternary Kernel Throughput** | — | — | **`455.4 GOPS`** (`ARM-NEON-SDOT`) |
| **Decoder Throughput (Mac CPU)** | — | — | **`~485 tokens/sec`** (`Q4_128`) |
| **14-Language Avg WER/CER vs. BF16** | `0.00%` (ref) | Exact parity | **`12.00%`** *(8/14 languages single-digit)* |
| **Languages Supported** | 14 + `auto` | 14 + `auto` | **14 + `auto`** (`en, es, fr, de, it, pt, nl, pl, el, zh, ja, ko, vi, ar`) |
| **Live Mic & Realtime Streaming** | — | Browser PWA | **Built-in (`--mic` & `--stream`, macOS `AudioToolbox`)** |

---

## 2. Base Model Architecture & Structural Surgery

### 2.1 Upstream `CohereAsrV2ForConditionalGeneration`
`CohereLabs/cohere-transcribe-2.0-nano` is an encoder-decoder speech model (~450M params):

- **Audio Frontend (`CohereAsrFeatureExtractor`)**:
  - 16 kHz mono PCM, pre-emphasis `0.97`, centered zero-padded 512-pt STFT, 400-pt symmetric Hann window (`periodic=False`), hop `160` (10 ms), 128 Slaney mel bins (`mel_filters [128, 257]`), `log(power @ mel_filters^T + 2^-24)`, unbiased Bessel per-bin normalization (`eps=1e-5`) over valid frames `N // 160` with tail zeroed.
- **Encoder (`CohereAsrV2Encoder`)**:
  - **8× Conv2D Subsampler**: `Conv2d(1→256, k=3, s=2, p=1) + SiLU` → `DWConv2d(256, k=3, s=2, p=1) + PWConv2d(256→256, k=1) + SiLU` → `DWConv2d(256, k=3, s=2, p=1) + PWConv2d(256→256, k=1) + SiLU` → flatten `[T/8, 256×16=4096]` → `Linear(4096→768)`.
  - **24 Macaron FastConformer Layers** (`hidden=768`, `ffn=2304`, `heads=8`, `head_dim=96`, `conv_kernel=9`, `rms_norm_eps=2.44140625e-10`, `rope_theta=10000.0`, `ff_residual_scale=0.5`):
    1. `0.5 × SwiGLU FFN1` (pre-RMSNorm, with biases)
    2. Bidirectional Self-Attention with per-head **QK-RMSNorm** (before RoPE) + RoPE (`o_proj` has bias; `q/k/v` have no bias)
    3. Conformer Conv Module: `PWConv1(768→1536) → GLU → DWConv1d(k=9, groups=768) → BatchNorm1d(eps=1e-5) → SiLU → PWConv2(768→768)`
    4. `0.5 × SwiGLU FFN2` (pre-RMSNorm, with biases)
  - Final `out_norm` (RMSNorm).
- **Multimodal Projector**: `Linear(768→1024, bias=False)`.
- **Decoder (`CohereAsrV2Decoder`)**:
  - 4 pre-RMSNorm Transformer layers (`hidden=1024`, `ffn=3072`, `heads=8`, `self_kv_heads=4` GQA, `cross_kv_heads=8`, `head_dim=128`, `vocab=16,384`, `eos_token_id=3`, `pad_token_id=2`).
  - Causal GQA self-attention applies per-head QK-RMSNorm + RoPE; cross-attention applies per-head QK-RMSNorm with **no RoPE** over projected encoder frames.
  - Tied/projected output head `proj_out(1024→16,384)` + SentencePiece-style BPE tokenizer (`▁` space marker + `<0xXX>` byte fallback).

### 2.2 Optimizations Before Quantization
1. **Stripped `alignment_head` (13.45M params)**: Used only for forced word-level timestamps; removing it saves ~27 MB BF16 with zero impact on transcription accuracy.
2. **Lossless `Conv1d(k=1)` → `nn.Linear` Rewrite**: All 48 pointwise convolutions (`conv.pointwise_conv1` and `conv.pointwise_conv2` across 24 layers, totaling 42.5M params) were rewritten as mathematically identical `nn.Linear` layers so every dense encoder projection (288 matrices total, ~354M weights) compresses to 1.58-bit `T2B128`.
3. **One-Shot Precomputed Cross-Attention K/V**: Because encoder hidden states are static during autoregressive decoding, all 4 decoder layers' cross-attention `k_norm(k_proj(enc_proj))` and `v_proj(enc_proj)` are computed once right after the encoder finishes.

---

## 3. Quantization Schemes

Three complementary quantization formats are used inside a single unified binary, matching each component's sensitivity and memory-bandwidth profile:

### 3.1 `T2B128` — 1.58-Bit Ternary Weight Networks (Encoder: 288 tensors, `89.65 MiB`)
Each output row of a `[O, I]` weight matrix is split into groups of `G = 128` weights (`w_g`):
$$\Delta = 0.7 \cdot \text{mean}(|w_g|), \qquad t_i = \text{sign}(w_i) \cdot \mathbb{1}[|w_i| > \Delta] \in \{-1, 0, +1\}$$
$$s_{\text{base}} = \frac{\sum_i |w_i| \cdot \mathbb{1}[|w_i| > \Delta]}{\max\left(1, \sum_i \mathbb{1}[|w_i| > \Delta]\right)}, \qquad s_{\text{final}} = \text{FP16}(s_{\text{base}} \cdot \alpha_g)$$
where $\alpha_g$ (`scale_mult`) is a learned per-group scalar initialized to `1.0`.
- **Packing**: Each trit $t \in \{-1, 0, +1\}$ is encoded as `code = t + 1` $\in \{0, 1, 2\}$ in 2 bits; **4 trits pack per `uint8_t`** (`c0 | (c1 << 2) | (c2 << 4) | (c3 << 6)`), giving `I / 4` data bytes per row + `I / 128` IEEE-754 FP16 scales (**`2.125` bits/weight effective storage**, ~7.5× smaller than BF16).

### 3.2 `Q4_128` — Symmetric 4-Bit (Decoder: 45 tensors, `41.25 MiB`)
- Per-128-group symmetric quantization: `scale = FP16(amax / 7.0)`, `q = clamp(round(w / scale), -8, 7)`.
- **Packing**: 2 nibbles per `uint8_t` (`(q0 + 8) | ((q1 + 8) << 4)`), giving `I / 2` data bytes per row + `I / 128` FP16 scales.

### 3.3 `U8_ROW` — Per-Row UINT8 Embeddings (Decoder `embed_tokens`: 1 tensor, `16.06 MiB`)
- Per-vocabulary-row symmetric scale: `scale = amax(row) / 127.0`, `u8 = clamp(round(w / scale) + 128, 1, 255)`.
- Lookup dequantizes in a single multiply-add: `out[i] = (u8[i] - 128.0f) * scale[tok]`.

---

## 4. 14-Language 1.58-Bit Distillation Recipe

Implemented in [train_ternary_asr_full.py](file:///Users/deepeshbansal/ondevice-translate/modal_pipeline/train_ternary_asr_full.py).

### 4.1 Critical Engineering Lessons Learned (v1 → v3 → Production)
Early proof-of-concept iterations surfaced four make-or-break requirements for ternary Conformer QAT:
1. **Strict `.eval()` mode during QAT**: Putting the student encoder in `.train()` updates Conformer `BatchNorm1d` running statistics and enables dropout, immediately destroying step-0 parity (`162%` WER in v1). Keeping `student.eval()` preserves clean step-0 initialization.
2. **Optimal L2 TWN Threshold vs. Naive AbsMean**: Naive BitNet AbsMean (`round(clip(w / mean(|w|)))`) yielded `137.9%` 0-step WER, whereas optimal L2 TWN (`delta = 0.7 * mean(|w|)`) dropped 0-step PTQ error to **`54.73%`** across all 14 languages before a single gradient step.
3. **Zero-Shock Differential Learning Rates & Frozen Frontend**: Latent ternary weights sit near threshold boundaries `±delta`. Using `lr=1e-3` caused violent trit-flipping shock (collapsing `proj_cos` from `0.515 → 0.273`). Calibrating differential LRs (**`8e-5`** ternary latent weights / **`3e-4`** per-group `scale_mult` / **`2e-5`** norms & projector) while freezing the acoustic `subsampler` and `depthwise_conv` filters produced smooth, monotonic convergence.
4. **Two-Phase Frozen-Trit Polish**: During STE training, boundary weights still flip slightly at the end of cosine decay. Adding **Phase 2 (`steps 19,001 → 22,000`)** calls `freeze_trits()` to lock every discrete `{-1, 0, +1}` weight as `int8` and continues polishing only the continuous `scale_mult`, RMSNorms, biases, and projector — cutting KL down to **`0.044`** and pushing `proj_cos` to **`0.9275`**.

### 4.2 Distillation Loss
Frozen BF16 `CohereLabs/cohere-transcribe-2.0-nano` serves as the online teacher on every batch:
$$\mathcal{L} = \mathcal{L}_{\text{layers}} + \mathcal{L}_{\text{proj}} + 1.5 \cdot \mathcal{L}_{\text{KL}}(T=1.5)$$
- **12-layer normalized encoder MSE** (even layers `2, 4, …, 24`), masked to valid audio frames.
- **Multimodal projector MSE** matching `teacher.multi_modal_projector(t_enc)` and `student.multi_modal_projector(s_enc)`.
- **Sharp Decoder KL Divergence** (`T = 1.5`, `weight = 1.5`) on teacher vs. student decoder logits over valid transcript tokens conditioned on each clip's exact 6-token language prompt.

### 4.3 14-Language Training Data (21 Parallel Ungated HF Parquet Streams)
Total audio seen across 22,000 steps: **2.43 million utterances** (`6,000 × 64` on 1× H100 + `16,000 × 128` on 1× B200 with `@torch.compile` fused Triton `_twn_ste_fused` kernels), filtered to `0.75s–12.0s` at 16 kHz mono with mild random gain augmentation (`0.75×–1.25×`):

| Language | Weight | Datasets (train splits) |
|---|---:|---|
| `en` | 3 | `openslr/librispeech_asr` (`clean/train.360` ×2, `other/train.500` ×1) |
| `es, fr, de, it, pt, nl, pl` | 2 each | `facebook/multilingual_librispeech` (respective language `train` splits) |
| `el` | 2 | `google/fleurs` (`el_gr/train`) |
| `zh` | 3 | `carlot/aishell1` (`train` ×2, spaces stripped) + `google/fleurs` (`cmn_hans_cn/train` ×1) |
| `ja` | 3 | `japanese-asr/ja_asr.jsut_basic5000` ×1 + `ja_asr.reazonspeech_test` ×1 + `google/fleurs` (`ja_jp/train` ×1) |
| `ko` | 3 | `Bingsu/zeroth-korean` (`train` ×2) + `google/fleurs` (`ko_kr/train` ×1) |
| `vi` | 3 | `AILAB-VNUHCM/vivos` (`train` ×2) + `google/fleurs` (`vi_vn/train` ×1) |
| `ar` | 3 | `MohamedRashad/SADA22` (`train` ×2) + `google/fleurs` (`ar_eg/train` ×1) |

### 4.4 Convergence Trajectory (Verified from `overnight_summary.json`)

| Step | Phase | Batch | Loss | `proj_cos` | Decoder KL | 14-Lang Avg WER/CER |
|---:|---|---:|---:|---:|---:|---:|
| 0 | PTQ | — | `6.5871` | `0.4734` | `2.102` | `54.73%` |
| 2,000 | QAT | 64 | `1.7130` | `0.8208` | `0.294` | `31.68%` |
| 6,000 | QAT | 64 | `1.2503` | `0.8631` | `0.178` | `33.35%` |
| 8,000 | QAT | 128 | `0.9770` | `0.8891` | `0.116` | `23.03%` |
| 10,000 | QAT | 128 | `0.8366` | `0.9017` | `0.084` | `17.59%` |
| 12,000 | QAT | 128 | `0.8208` | `0.9069` | `0.086` | `15.83%` |
| 14,000 | QAT | 128 | `0.6987` | `0.9147` | `0.073` | `15.37%` |
| 16,000 | QAT | 128 | `0.7289` | `0.9133` | `0.094` | `12.55%` |
| 18,000 | QAT | 128 | `0.6413` | `0.9227` | `0.059` | `13.74%` |
| 20,000 | **Polish (Frozen Trits)** | 128 | `0.5815` | `0.9263` | `0.049` | `13.46%` |
| **22,000** | **Polish (Frozen Trits)** | 128 | **`0.5863`** | **`0.9265`** | **`0.051`** | **`12.00%`** |

### 4.5 Final Per-Language WER/CER (Step 22,000 vs. BF16 Teacher on 14 Official Test Clips)

| Language | 0-Step PTQ | Final Step 22,000 | Notes |
|---|---:|---:|---|
| **Spanish (`es`)** | `70.0%` | **`0.0%`** | Exact match to BF16 |
| **German (`de`)** | `20.0%` | **`0.0%`** | Exact match to BF16 |
| **Italian (`it`)** | `5.6%` | **`0.0%`** | Exact match to BF16 |
| **Vietnamese (`vi`)** | `75.0%` | **`4.2%`** | 1 word difference |
| **Arabic (`ar`)** | `0.0%` | **`5.3%`** | Exact words (trailing period only) |
| **Greek (`el`)** | `41.3%` | **`8.7%`** | Single-digit WER |
| **Japanese (`ja` CER)** | `93.9%` | **`9.1%`** | 1 kanji homophone (`時期` vs `磁気`) |
| **English (`en`)** | `9.5%` | **`9.5%`** | Exact words (added quotes around `"Obscenity Initiative"`) |
| **Dutch (`nl`)** | `60.0%` | **`12.0%`** | Down from `108%` mid-run spike |
| **Portuguese (`pt`)** | `22.2%` | **`16.7%`** | Clean punctuation & phrasing |
| **French (`fr`)** | `93.1%` | **`20.7%`** | -72.4 pts vs. PTQ |
| **Korean (`ko`)** | `96.4%` | **`25.0%`** | Eliminated PTQ repetition loops |
| **Polish (`pl`)** | `85.7%` | **`26.2%`** | -59.5 pts vs. PTQ |
| **Chinese (`zh` CER)** | `93.4%` | **`30.8%`** | English proper name transliterated phonetically |
| **14-Lang Average** | **`54.73%`** | **`12.00%`** | **8 of 14 languages single-digit** |

---

## 5. Single-File `CNRD v1` Binary Container

Defined in [engine/cnrd_format.h](file:///Users/deepeshbansal/ondevice-translate/engine/cnrd_format.h) and loaded via zero-copy `mmap()` (native) or buffer pointer (WASM) in [engine/cnrd_loader.c](file:///Users/deepeshbansal/ondevice-translate/engine/cnrd_loader.c).

### Layout
```
[ 0 .. 255 ]            CNRDHeader (fixed 256 bytes, magic="CNRD", version=1, model hyperparams & offsets)
[ 256 .. ]              CNRDTensorEntry[906] (fixed 120 bytes/entry: name[64], dtype, ndims, dims[4], data/scale offsets & sizes)
[ 64B aligned ]         Embedded Hugging Face tokenizer.json (1,816,684 bytes)
[ 64B aligned blobs ]   906 tensor payloads & scale tables, every buffer 64-byte aligned for SIMD loads
```

### Exact Storage Breakdown (`exports/cohere-nano-redux.bin`)

| Dtype | Tensors | Size | Role |
|---|---:|---:|---|
| `T2B128` | 288 | `89.65 MiB` | All 24 FastConformer encoder projections (FFN1/2, Q/K/V/O, PWConv1/2) |
| `Q4_128` | 45 | `41.25 MiB` | All 4 decoder layers (self-attn, cross-attn, SwiGLU MLP) + `proj_out` |
| `U8_ROW` | 1 | `16.06 MiB` | Decoder token embedding table (`16384 × 1024`) |
| `F32` | 572 | `18.27 MiB` | Conv2D subsampler, DWConv1d, RMSNorms, BatchNorm stats, biases, projector, `mel_filters` |
| Vocab JSON + headers | — | `1.84 MiB` | Embedded `tokenizer.json` + aligned header & descriptor table |
| **Total** | **906** | **`167.07 MiB`** | **Single self-contained `mmap()` file (`175,184,448` bytes)** |

---

## 6. Standalone C11 / ARM NEON Inference Engine

The engine compiles to a **`119 KB`** standalone binary (`engine/build/cohere-redux`) and a shared library (`engine/build/libcnrd.dylib`) with **zero third-party dependencies** (`-std=c11 -O3 -mcpu=native -lm -pthread`, plus `-framework AudioToolbox` on macOS for mic capture).

### 6.1 Key Kernel Optimizations ([engine/kernels.c](file:///Users/deepeshbansal/ondevice-translate/engine/kernels.c))
1. **Register-Pinned, Pre-Deinterleaved `T2B128` NEON `sdot` Matmul (`455.4 GOPS`)**:
   - Input activations `[T, I]` are quantized dynamically per 128-element group to `int8_t` + `float` scale and pre-deinterleaved into 4 stride-4 lanes once per row so the inner dot-product uses fast single-cycle `vld1q_s8` loads (eliminating `O × T` `vld4q_s8` calls).
   - Frames are tiled in L1-resident blocks of `T_TILE = 32`. For each output row `o` and group `g`, 32 packed ternary bytes (128 trits) are unpacked **once** into 8 ARM64 NEON registers (`a0..a3`, `b0..b3`) via bitwise shifts/masks (`(p >> shift) & 3 - 1`) — **zero RAM dequant buffer** — and reused across all 32 frames with dual-accumulator `vdotq_s32`.
2. **Persistent Pthread Worker Pool**: Eliminates per-layer `pthread_create`/`pthread_join` overhead (~600 matmuls per utterance) with a reusable condition-variable worker pool + reusable quantization scratch buffers.
3. **NHWC Subsampler + Multi-Threaded Attention** ([engine/cohere_asr.c](file:///Users/deepeshbansal/ondevice-translate/engine/cohere_asr.c)):
   - Keeps the 8× Conv2D subsampler internally in NHWC layout so the two `1×1` pointwise convs (`256→256`) execute directly as multi-threaded NEON `cnrd_f32_matmul` calls with zero transposes.
   - Fuses Conformer `BatchNorm1d` (`w / sqrt(var + 1e-5)` and `b - mean * scale`) once at load time.
   - Parallelizes bidirectional encoder self-attention across all 8 heads.
4. **Built-In Detokenizer, WAV Reader & Chunking**:
   - Minimal zero-dependency JSON parser extracts the `16,384`-token vocabulary and special-token flags directly from `m->vocab_json`, handling UTF-8 `▁` replacement, `<0xXX>` byte fallback, and leading-space stripping across all 14 scripts.
   - Built-in RIFF WAV parser (PCM16 & IEEE Float32) + >35s silence-aware chunking (splits at the quietest 100 ms energy window in `[30s, 35s]`).
5. **WASM SIMD128 Support**: [engine/wasm_kernels.c](file:///Users/deepeshbansal/ondevice-translate/engine/wasm_kernels.c) compiles cleanly with `clang --target=wasm32 -msimd128 -O3` to a `4.5 KB` freestanding object file (`engine/build/wasm_kernels.o`).

---

## 7. Verification & Apple Silicon Benchmarks

### 7.1 Layer-by-Layer Numerical Parity vs. PyTorch
Verified on `exports/verify_fixture/test_en.wav` against dequantized PyTorch FP32 reference tensors (`exports/verify_fixture/ref_en.npz`):

| Stage | Shape | Cosine Similarity | Notes |
|---|---|---:|---|
| Log-Mel (`cnrd_extract_mel` vs. NumPy) | `(1003, 128)` | **`1.000000`** | `max_abs = 0.00034` |
| Subsampler Output | `(126, 768)` | **`0.999712`** | Exact NHWC→NCHW match |
| Encoder Layer 0 Output | `(126, 768)` | **`0.999967`** | With INT8 activation quant |
| Full 24-Layer Encoder Output | `(126, 768)` | **`0.998445`** | All 288 `T2B128` layers |
| Multimodal Projector Output | `(126, 1024)` | **`0.998500`** | — |
| Step-0 Decoder Logits | `(16384,)` | **`0.998607`** | **5/5 exact top-5 token match** (`[10994, 9342, 2155, 7248, 609]`) |

### 7.2 End-to-End Apple Silicon CPU Latency (Final Step-22k `cohere-nano-redux.bin`)
Measured with `./engine/build/cohere-redux exports/cohere-nano-redux.bin <wav> --lang <lang> --bench 2` on 10.02s multilingual clips:

| Lang | `mmap` | Mel | Encoder (24L T2B128) | Decoder (4L Q4) | Total Latency | Speed | Output |
|---|---:|---:|---:|---:|---:|---:|---|
| `en` | `11.2 ms` | `24.9 ms` | `255.1 ms` | `74.5 ms` | **`354.5 ms`** | **`28.3× RT`** | `Congress began funding the "Obscenity Initiative" in fiscal 2005 and specified that the FBI must devote 10 agents to adult pornography.` |
| `de` | `4.5 ms` | `24.6 ms` | `257.2 ms` | `112.3 ms` | **`394.1 ms`** | **`25.4× RT`** | `Am späten Sonntag kündigte der Präsident der Vereinigten Staaten Donald Trump in einer durch den Pressesekretär verlesenen Erklärung an, dass die US-Truppen Syrien verlassen würden.` |
| `es` | `4.7 ms` | `25.8 ms` | `258.3 ms` | `83.4 ms` | **`367.6 ms`** | **`27.3× RT`** | `Agite ambos polvos secos juntos y después de hacerlo con las manos higienizadas y húmedas, exprímalos para formar una bola.` |
| `ja` | `5.4 ms` | `26.8 ms` | `258.8 ms` | `63.7 ms` | **`349.3 ms`** | **`28.7× RT`** | `ロスB数が小さいほど、時期判定に関して、星の活性が低下するわけです。` |
| `ar` | `5.1 ms` | `26.8 ms` | `258.0 ms` | `106.9 ms` | **`391.8 ms`** | **`25.6× RT`** | `لا تجعل القماش يصبح ساخنا أو أكثر من اللازم، مما قد يؤدي إلى انكماجه أو احتراقه في أسوأ الحالات.` |

---

## 8. Live Mac Microphone & Realtime Streaming (`--mic` / `--stream`)

Implemented natively in [engine/main.c](file:///Users/deepeshbansal/ondevice-translate/engine/main.c) using macOS's built-in `AudioToolbox` (`AudioQueueNewInput`, 16 kHz mono 16-bit PCM):

- **Push-to-Talk Mode (`--mic`)**: Loads `cohere-nano-redux.bin` once via `mmap()`. Press `Enter` to start recording and `Enter` to transcribe (~200–400 ms).
- **Realtime Streaming Mode (`--stream`)**:
  - Captures continuous 50 ms audio chunks into a thread-safe sliding buffer with a **250 ms idle pre-roll** so initial syllables are never clipped.
  - Energy-based VAD (`--vad-thresh`, default `0.012`) gates inference so silence produces zero hallucinations and zero wasted CPU.
  - While speaking, re-decodes the active speech window every `--step-ms` (default `350 ms`) and updates dimmed live text in place using ANSI cursor save/restore (`\x1b[s` / `\x1b[u\x1b[J`).
  - After `--pause-ms` (default `850 ms`) of silence — or 18s continuous speech — commits the finalized sentence permanently with latency stats and immediately begins listening for the next utterance. `Ctrl+C` flushes any in-progress speech and exits cleanly.

---

## 9. Quickstart & File Map

### Build & Run
```bash
# Build native 119 KB CLI, libcnrd.dylib, and kernel unit tests
make -C engine all
make -C engine test

# 1. Transcribe a WAV file
./engine/build/cohere-redux exports/cohere-nano-redux.bin exports/verify_fixture/test_en.wav --lang en

# 2. Live Mac push-to-talk microphone
./engine/build/cohere-redux exports/cohere-nano-redux.bin --mic --lang auto

# 3. Realtime streaming STT on Mac microphone
./engine/build/cohere-redux exports/cohere-nano-redux.bin --stream --lang en

# 4. Python CLI wrapper (auto-resamples WAV/FLAC/OGG, optional Hy-MT3 translation)
uv run ondevice-translate redux sample.wav --source-lang auto --to Spanish
```

### Repository File Map
| Path | Purpose |
|---|---|
| [engine/cnrd_format.h](file:///Users/deepeshbansal/ondevice-translate/engine/cnrd_format.h) | `CNRD v1` binary header (256B), tensor descriptor (120B), and dtype enum |
| [engine/cnrd_loader.h](file:///Users/deepeshbansal/ondevice-translate/engine/cnrd_loader.h), [engine/cnrd_loader.c](file:///Users/deepeshbansal/ondevice-translate/engine/cnrd_loader.c) | Zero-copy `mmap()` & memory-buffer loader |
| [engine/kernels.h](file:///Users/deepeshbansal/ondevice-translate/engine/kernels.h), [engine/kernels.c](file:///Users/deepeshbansal/ondevice-translate/engine/kernels.c) | `455 GOPS` ARM NEON `T2B128` / `Q4_128` kernels, persistent pthread pool, RMSNorm, RoPE, DWConv1d, 512-pt FFT mel extractor |
| [engine/cohere_asr.h](file:///Users/deepeshbansal/ondevice-translate/engine/cohere_asr.h), [engine/cohere_asr.c](file:///Users/deepeshbansal/ondevice-translate/engine/cohere_asr.c) | Complete end-to-end FastConformer + 4-layer KV-cached decoder + BPE detokenizer + WAV loader + >35s chunking |
| [engine/main.c](file:///Users/deepeshbansal/ondevice-translate/engine/main.c) | Standalone CLI (`WAV`, `--mic` push-to-talk, `--stream` realtime VAD streaming) |
| [engine/wasm_kernels.c](file:///Users/deepeshbansal/ondevice-translate/engine/wasm_kernels.c) | Freestanding `wasm32 -msimd128` ternary/Q4 kernels |
| [runtime/cnrd_native.py](file:///Users/deepeshbansal/ondevice-translate/runtime/cnrd_native.py), [runtime/cli.py](file:///Users/deepeshbansal/ondevice-translate/runtime/cli.py) | Thin `ctypes` wrapper around `libcnrd.dylib` & `ondevice-translate redux` CLI |
| [modal_pipeline/train_ternary_asr_full.py](file:///Users/deepeshbansal/ondevice-translate/modal_pipeline/train_ternary_asr_full.py) | 14-language 2-phase (QAT + Frozen-Trit Polish) Modal GPU distillation & auto-packer |
| [exports/cohere-nano-redux.bin](file:///Users/deepeshbansal/ondevice-translate/exports/cohere-nano-redux.bin) | Final step-22,000 packed `167.07 MiB` 1.58-bit multilingual model |
