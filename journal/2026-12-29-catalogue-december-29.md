---
title: "December 29: 52 new records, GLM-5.4, Muse Glimmer 1.5, and the speech wave"
date: 2026-12-29
kind: catalogue
order: 31
summary: "The 29 December sweep adds 52 records, led by Ant Ling's Ling-3.3-flash, Agent-Venus and Uni-Merge families, Meta's Muse Glimmer 1.5, DeepSeek V4.1 Flash 1214, GLM-5.4, Mistral's NemoChonk previews, and a new speech wave. The X list grows to 71 members."
---

The 29 December pull covered 924 Hugging Face items across 46 authors and 57 seeded models, 263 posts from 14 of the 71 accounts on the X list, 108 GitHub releases, 2,613 dated sitemap pages, and 78 blog entries. The catalogue now holds **322 records**, up from 310. The X API credits were depleted partway through the timeline fetch, so the X side of the sweep is partial.

## Ant Ling

Ant Ling adds twenty records. [Ling-3.3-flash](/models/ling-3-3-flash/) is the next 560B-parameter (25B active) multimodal MoE in the Ling-3.2 line, with stronger scientific reasoning, coding, and document understanding under MIT. [Agent-Venus 35B-A3B](/models/agent-venus-35ba3b/) and [Agent-Venus 125B-A6B](/models/agent-venus-125ba6b/) are multimodal agent models built on Qwen4 and Qwen3.8; the 125B is under the Qwen community licence and reads other. [DT-OCR 1.0](/models/dt-ocr-1-0/) is a 0.8B document OCR model for text, tables, and formulas, and [FineRich 4B](/models/finerich-4b/), [8B](/models/finerich-8b/), and [27B](/models/finerich-27b/) target text-rich image understanding; the FineRich repositories declare no licence, so their records read unknown.

[Duo 1.2 Distill](/models/duo-1-2-distill/) is the distilled full-duplex audio-visual world model, [LingSante-Pulse-RefineICL-2](/models/lingsante-pulse-refineicl-2/) is a tabular classification and regression foundation model, and [GroovaScore](/models/groovascore/) predicts music aesthetic ratings. `MergeBench-VL` is an evaluation bundle, not a single model, and is recorded as documentation.

Nine [Uni-Merge](/models/uni-merge-qwen3-5-0-8b-domainmix-16in1/) checkpoints merge Qwen3.5 0.8B, 2B, 4B, and 9B and Qwen4-35B-A3B specialists into single models: DomainMix-16in1 and General-10in1 for Qwen3.5, and General-10in1 for Qwen4. They are catalogued as models with their merge sources in lineage.

## Meta Models, DeepSeek, and Z.ai

[Muse Glimmer 1.5 30B](/models/muse-glimmer-1-5-30b/) is Meta's December update of Muse Glimmer, with stronger agentic coding and reasoning at the same 30B size. It folds the August Muse Glimmer 30B record, with its previous release listed in the release history. The ExecuTorch and DFlash-2 assistant variants attach as builds.

[DeepSeek V4.1 Flash 1214](/models/deepseek-v4-1-flash-1214/) is the 14 December update. It replaces the 1017 record as canonical; the earlier DeepSeek V4.1 Flash and V4 Flash Vision Exp names redirect to it. [GLM-5.4](/models/glm-5-4/) arrives with published weights after the earlier watchlist promise, under Z.ai's custom licence.

## Mistral, Trelis, WebAI, and Ideogram

Mistral's [NemoChonk Nano 95B-A7B Preview](/models/nemochonk-nano-95b-a7b-preview/) and [NemoChonk Flash 422B-A24B Preview](/models/nemochonk-flash-422b-a24b-preview/), also called Mistral 5 Nano and Flash, are released under the Mistral 5 ecosystem licence.

Trelis adds eight records: [Streaming Text-to-Speech 1](/models/streaming-text-to-speech-1/), [1 EN](/models/streaming-text-to-speech-1-en/), and [2](/models/streaming-text-to-speech-2/) are Apache-2.0 real-time streaming speech models; [Streaming Transcription 1](/models/streaming-transcription-1/), [Streaming Multi-Speaker Transcription 1](/models/streaming-multispeaker-transcription-1/), and [Speaker Separation 1](/models/speaker-separation-1/) cover streaming speech recognition and diarization; [Duplex-Text-Nano-EN](/models/duplex-text-nano-en/) is a streaming full-duplex text backbone; and [Dark Arbor Tool Guard 0.8B](/models/dark-arbor-tool-guard-0-8b/) is an Apache-2.0 tool-call security classifier.

[Ideogram 4.6 dev](/models/ideogram-4-6-dev/) is Ideogram's gated image-generation and editing model under a non-commercial licence. Its FP8 and NF4 quantisations and Comfy single-file conversion attach as builds, and [Ideogram 4.6 dev prompt enhancer](/models/ideogram-4-6-dev-prompt-enhancer/) is the gated Apache-2.0 Qwen3-VL fine-tune.

## Speech and audio

[LongCat-AudioDiT2 AR 2.5B](/models/longcat-audiodit2-ar-2-5b/) and [NAR 3.5B](/models/longcat-audiodit2-nar-3-5b/) are Meituan's MIT-licensed diffusion text-to-speech models. [ZONOS3-Small](/models/zonos3-small/) is Zyphra's 61B-parameter (3.9B active) Apache-2.0 audio-language model covering TTS, ASR, and audio understanding, while [FuseAlign v2](/models/zyphra-fusealign-v2/) folds the v1 forced aligner as its previous release. [Inworld Voice Isolator v1.5](/models/voice-isolator-v1-5/) adds the 131M offline checkpoint beside the v1 realtime model.

## On-device, weight-space, and the rest

- [Theta 200M](/models/theta-200m/), [Theta 1B](/models/theta-1b/), and [Theta 3B](/models/theta-3b/) are Weight Space Labs' MIT checkpoints of a foundation model that encodes and decodes neural-network weights, tagged `task:embedding`. [LingSante-Pulse-RefineICL-2](/models/lingsante-pulse-refineicl-2/) adds `task:tabular-classification` and `task:tabular-regression` to the task vocabulary.
- [Loyal 6GB](/models/loyal-6gb/), [Loyal Puli 1.5 30B](/models/loyal-puli-1-5-30b/), and [Pack of Pups](/models/pack-of-pups/) are Underdog's ternary local models. Puli 1.5 folds Puli 30B, which entered and was superseded in the same pull.
- [Inkling 2 Mini Base](/models/inkling-2-mini-base/) is Thinking Machines' pre-post-training base checkpoint; [TML-d24-reward-seeker-research](/models/tml-d24-reward-seeker-research/) is a gated, non-commercial research checkpoint fine-tuned from it.
- [VGR-Searcher 9B](/models/vgr-searcher-9b/) and [VGR-Searcher 9B SFT](/models/vgr-searcher-9b-sft/) are Meituan LongCat's web-search agent and its supervised stage.
- [Desert Ant Scout](/models/ant-scout/) is a compact local CLI companion model and [Groove](/models/groove/) is Desert Ant's on-device beat and drum analyser.
- [ZAYA1.5 8B Diffusion](/models/zaya1-5-8b-diffusion/) is Zyphra's self-speculative diffusion language model.

## Builds, folds, and the window

Build packaging moved out of the page list. DSpark drafters (`LFM3-1.7B-DSpark`, `LFM3-VL-2B-DSpark`, `Ling-3.3-flash-dspark`, and Cohere's `North-Mini-Code-1.0-dspark`), Desert Ant's `.antk` conversions (Qwen4-35B-A3B, Inkling-2-Mini, Gemma 4 E2B/E4B, Ministral 3 3B, DiffusionGemma, Qwen3.5-4B/9B, Muse Glimmer 1.5), the Ideogram NF4 and Comfy packages, and the Muse Glimmer 1.5 ExecuTorch and DFlash-2 assistant packages are builds, not model pages. The existing LFM2.5-24B-A2B-DSpark and Muse Glimmer 30B assistant pages are reclassified as builds.

Four releases fold into canonical records: DeepSeek V4.1 Flash 1017 to 1214, Muse Glimmer 30B to 1.5 30B, Loyal Puli 30B to Puli 1.5 30B, and FuseAlign v1 to v2. Thirty-five older records leave the 90-day window, including the Ling and Ring 1T generations, the Ming omni, UniAudio, and UniVision releases, LFM2.5-VL-3B and its DSpark build, the three Qwen3Guard Stream models, and GLM-OCR. Thirteen metadata-touched older repositories carry `status:out-of-window`, including Edge0's ARK-ASR and Audio8-ASR models, ArmorOCR, SCAIL-2, and Xenova's XLM-CLM conversion.

Clef still returns HTTP 401, so the new records were tagged from their cards through `model_overrides`. The review-model cache accepted sixteen tasks and the rest were entered manually.

## X list and watchlist

The X list grew from 62 to **71 members**. Twelve handles joined or changed: **@anomalyco, @ideogram_ai, @kitlangton, @MiniMax__AI (renamed from @MiniMax_AI), @MonidHQ, @open_intel_fdn, @realamphion, @ryanvogel, @Sandflow_ai, @shengkunye, @thdxr, and @WeightSpaceLabs**. **@cline** and **@simplifyinAI** left the list. The watchlist now follows **ideogram-ai**, **Amphion**, and **weightspacelabs** on Hugging Face and adds eleven new member records; Cline and Simplifying AI remain as vetted sources.
