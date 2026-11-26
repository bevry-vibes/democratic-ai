---
title: "ERNIE 5.5 Flash opens, Ling-3.2-air lands, and Trelis opens its duplex speech stack"
date: 2026-11-26
kind: catalogue
order: 2
summary: "Nine new records from the 26 November sweep: Baidu's Apache-2.0 ERNIE 5.5 Flash Preview, Ant Ling's MIT-licensed Ling-3.2-air, Trelis's duplex speech models and voice tools, and Ishiki's ASR and deepfake detectors. Ternary Bonsai 2.5 and Edge0's 120B and 145B attach as builds."
---

The 26 November sweep covered all six sources and 1,022 posts from the 56 accounts on the X list. Nine records are new. Two labs joined the watchlist, and twenty-one older repositories returned to the raw feed without becoming releases.

## ERNIE 5.5 Flash opens under Apache-2.0

[Baidu's ERNIE 5.5 Flash Preview](/models/ernie-5-5-flash-preview/) is the first post-trained model on ERNIE 5.5 Flash Base. It has 280B total parameters, 14B active per token, a 1M-token context, and a DSpark draft head for speculative decoding. The preview is Apache-2.0, while the Base remains under its own terms. The FP8 and BF16 packages attach to the preview as builds.

## Ant Ling's Ling-3.2-air

[Ling-3.2-air](/models/ling-3-2-air/) is MIT-licensed and has 124B total parameters with 5.5B active. It shares the native multimodal architecture of Ling-3.0-flash-VL and improves on it in workflow automation and document reasoning: AutomationBench-AA rises from 15.7% to 61%, and Terminal-Bench 4.0 from 0% to 27%. The card reports an Artificial Analysis Intelligence Index of 23.

## Trelis releases a duplex speech stack

[Trelis Research](https://x.com/TrelisResearch) joined the watchlist. Its [Duplex 1 · 200M](/models/duplex-1-200m/) and [Duplex 1 · 1.2B](/models/duplex-1-1-2b/) are full-duplex speech-to-speech research models under Apache-2.0, trained from scratch on about 10,700 hours of English conversation. Both release their Mimi-token training datasets, so the weights and the pre-training data are auditable. Duplex 0 folds into the 200M record as its previous release.

The same lab publishes a gated [voice isolator](/models/trelis-voice-isolator/) and [barge-in detector](/models/barge-in-detector/) for voice agents, and an [Egyptian Arabic TTS](/models/egyptian-arabic-tts-research/) fine-tune of VoxCPM2 under CC-BY-NC-4.0. The last is shared, not reciprocal: the weights are open and the licence forbids commercial use.

## Ishiki's single-checkpoint ASR and deepfake detector

[Ishiki-ASR-1.0](/models/ishiki-asr-1-0/) is a 13.3B CC-BY-4.0 English ASR model. It packs seven open speech models into one checkpoint by weight-space programming, and its card reports 3.75% average WER across the ten public Open ASR Leaderboard sets. Version 0.5 folds into the same record as its previous release.

[Ishiki-Deepfake-0.5](/models/ishiki-deepfake-0-5/) is an MIT-licensed audio deepfake and anti-spoofing detector built on Wav2Vec2-XLS-R and AASIST, with 86.8M and 318M checkpoints and its calibration data released.

## Builds, not pages

- **Ternary Bonsai 2.5 27B** from Prism ML is a ternary, 5.9 GB derivative of Qwen3.8 27B. Its GGUF and MLX packages attach to [Qwen3.8-27B](/models/qwen3-8-27b/) as builds.
- **Edge0 120B and 145B** are quantised packages of Qwen3.8-Flash-Next. They attach to [Qwen3.8-Flash-Next](/models/qwen3-8-flash-next/) instead of opening pages.
- The LingSante 3.1 Flash MXFP4 package moves from a page to a build on [LingSante 3.1 Flash](/models/lingsante-3-1-flash/).

## The window and the X list

Twenty-one repositories whose metadata moved on 24 November sit outside the 90-day window. Most are older parts of Mistral's line, including Mistral 7B and Mixtral 8x7B. They carry `status:out-of-window` and do not get pages: a metadata edit is not a new release.

The X list now has 56 accounts. The catalogue holds 279 records.
