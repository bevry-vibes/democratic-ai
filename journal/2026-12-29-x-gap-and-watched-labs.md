---
title: "X gap and watched labs: 64 more records, from FLiTo to REKI"
date: 2026-12-29
kind: catalogue
order: 35
summary: "Filling the X-timeline gap in the browser and following Kyutai, Cactus Compute, and Ampixa Labs on Hugging Face adds 64 records, bringing the catalogue to 424. Highlights include Apple's FLiTo, NVIDIA's Nemotron Cascade-3 and Decision-8B, Kyutai's AURA, CADRE, MIRAGE and REKI families, and 23 Ampixa Nepal-language models."
---

The X API credits ran out after 14 accounts in the morning sweep, so the list timeline since 14 December was read with the browser instead: 614 posts from 58 accounts, 551 of them from the 57 accounts the API never reached. The gap pass added **16 roots** and attached **3 builds**: dots.scribe's FP8 packaging to [dots.scribe](/models/dots-scribe/), Fermion Research's [Neutrino-2](/models/inkling-2-mini/) compression to Inkling-2-Mini, and NVIDIA's NVFP4 packaging to [Nemotron-3.5-Decision-8B-BF16](/models/nvidia-nemotron-3-5-decision-8b-bf16/).

The same pull followed the three labs added to the watchlist after the morning list review. Kyutai contributes **25 roots** and Ampixa Labs **23**. Cactus Compute adds no root this time: Needle 3 is outside the 90-day window, the Cactus repository is runtime binaries, and Nemotron-3.5-120B-CQ is a quantized build. The catalogue now holds **424 records**, up from 361.

## From the X gap

- Apple's [FLiTo](/models/flito/) is an image-to-3D model built with MLX and Gaussian splatting under the **Apple Machine Learning Research Licence**; the licence is classified as use-restricted.
- [dots.scribe](/models/dots-scribe/) and [dots.scribe-mini](/models/dots-scribe-mini/) are Apache-2.0 speaker-attributed speech-recognition models, fine-tuned from Qwen3-Omni 30B-A3B and Qwen3-ASR 1.7B.
- [Thinkcat](/models/thinkcat/) is a scikit-learn-compatible tabular foundation model under the Thinkcat non-commercial licence, adding the first records tagged `task:tabular-classification` and `task:tabular-regression`.
- InternLM's [Sage-NCP-Preview-9B-Instruct](/models/sage-ncp-preview-9b-instruct/), [Agent](/models/sage-ncp-preview-9b-agent/), and [Blender](/models/sage-ncp-preview-9b-blender/) are Apache-2.0 next-concept-prediction variants; [Sage-A1.5-27B](/models/sage-a1-5-27b/) is InternScience's Apache-2.0 vision-language agent model.
- [SenseNova-Decision-4B](/models/sensenova-decision-4b/) is an Apache-2.0 multimodal decision model; [Kreflux-Reward-9B](/models/kreflux-reward-9b/) is an Apache-2.0 reward model; [Wall-Brain-9B-0930](/models/wall-brain-9b-0930/) is an Apache-2.0 robotics vision-language model.
- NVIDIA adds [Nemotron-Labs Cascade-3-30B-A3B](/models/nemotron-labs-cascade-3-30b-a3b/), a 30B-A3B MoE, and [Nemotron-3.5-Decision-8B-BF16](/models/nvidia-nemotron-3-5-decision-8b-bf16/) under OpenMDW-1.1. The BF16 repository is the root release, so a root override keeps the BF16 build marker from turning it into a build; its NVFP4 sibling attaches as a build.
- [Drama-3-Japanese-v2](/models/drama-3-japanese-v2/) is a Japanese fine-tune of Fish Audio's Drama 3 under the Fish Audio community licence. [Minimax-H3 Singularity V3](/models/minimax-h3-singularity-v3/) is a fine-tune and merge of MiniMax H3 under the MiniMax H3 community terms. [GAE-D128-1B](/models/gae-d128-1b/) is TencentARC's geometry-native video model under academic-use terms.

## From the watched labs

- **Kyutai** brings its [AURA](/models/aura-5b/) audio-driven avatars, the [CADRE](/models/cadre-2x32x32-multires/) causal video autoencoders, the [DSWM](/models/dswm/), [SCWM](/models/scwm/), and [VWM](/models/vwm/) world models, the [MIRAGE](/models/mirage-qwen3-5-9b/) streaming video models, and the [REKI-2B](/models/reki-2b/) vision-language-action family with four task-specific variants. New `task:robot-control` vocabulary covers the REKI family. Kyutai's two Helium fastText classifiers are catalogued with an unknown licence because their cards state none.
- **Ampixa Labs** contributes Nepali and Nepal-language speech models: [audio8-nepali](/models/audio8-nepali/), [dua](/models/dua/), [tiny-swar](/models/tiny-swar/), [voxcpm2-nepali](/models/voxcpm2-nepali/), the gated Bantawa, Dhimal, Gurung, and Limbu TTS models, [news-tts](/models/news-tts/), [sanoasr](/models/sanoasr/), [sanoocr](/models/sanoocr/), [rani-asr](/models/rani-asr/), [khatraASR](/models/khatraasr/), and [khatraTTS](/models/khatratts/). It also adds [barga](/models/barga/), a Nepali classifier, [deva-ocr-75m-research](/models/deva-ocr-75m-research/), [talkinghead](/models/talkinghead/), the gated [Mitra D3](/models/mitra-detector-d3/) detector, the gated [Nepali ⇄ Newari/Tamang voice assistant](/models/nepa-newa-tamang-translator/), [jyoti](/models/jyoti/) (a speech codec tagged with the existing embedding task), and [yak-tokenizer](/models/yak-tokenizer/) (adding `task:tokenization`). Gated models carry `status:gated`.

## Curated out

Twelve older repositories that re-entered the feed through the watched-lab pull predate the 90-day window (including Kyutai's Pocket TTS and Sequential Helium, Cactus's Needle 3, Trelis's tiron, and five Ampixa releases) and are marked out-of-window. Five Ampixa archive and checkpoint repositories are marked `status:archive` and get no model page; the two Mitra LoRA adapters attach as adapter builds and the Cactus runtime is documentation. Qwen-Image-2.1 aged out of the window and its page was removed.

## Consumer coverage and checks

[Democratic-lingual](https://github.com/bevry-vibes/democratic-lingual) is updated with the new records: the translation table now maps **11 `task:translation` roots** (nine in the Indonesian id→en set, plus versorMT-EU10 and the gated Ampixa voice assistant), and the speech table maps **49 `task:speech-synthesis` roots** (21 direct candidates, 13 audio or speech-to-speech models, and 15 wrong-language or component records).

The pull ran with `--refresh` against 50 authors and 110 seeds, 0 request failures. Clef was working again: it reused 24 cached answers and accepted 19 tasks at the 0.8 threshold. All 64 new records have a task tag and a summary; the only unknown licences are Kyutai's two Helium fastText classifiers. The new Apple licence is classified use-restricted, and `status:archive` lets non-model archives stay in the raw feed without becoming pages.
