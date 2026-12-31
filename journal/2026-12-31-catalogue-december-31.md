---
title: "December 31: 9 new records, LLaDA3.0-Live, MiniCPM-o 5.5, and the X bookmark catch-up"
date: 2026-12-31
kind: catalogue
order: 36
summary: "The 31 December sweep adds nine open-weight records, led by Ant Ling's LLaDA3.0-Live and Air Preview, OpenBMB's MiniCPM-o 5.5, Meta's Stem Fission, atlas-tts, and Weave-8B. A browser bookmark and list capture, archived through social-export, adds 157 bookmarks and 100 new list posts. The catalogue holds 428 records."
---

The 31 December pull covered 1,089 Hugging Face items across 50 authors and 124 seeded models. The X list timeline and 157 new bookmarks were read in the browser and archived through [social-export](https://github.com/bevry-vibes/social-export) as X snapshots (292 records in `~/Social/x/`), so the catalogue can read them from the shared archive instead of a separate cache. The catalogue now holds **428 records**, up from 424.

## New records

- Ant Ling's [LLaDA3.0-Live](/models/llada3-0-live/) is an Apache-2.0 full-duplex Chinese/English speech-to-speech and TTS model; its [LLaDA3.0-Live-GUFF](/models/llada3-0-live/) quantisation attaches as a build. [LLaDA3.0-Air-Preview](/models/llada3-0-air-preview/) is an MIT block-diffusion image-text model fine-tuned from Ling-3.2-air, and [Uni-Merge-Qwen3.5-9B-Embodied-9in1](/models/uni-merge-qwen3-5-9b-embodied-9in1/) merges nine embodied models under Apache-2.0.
- [MiniCPM-o 5.5](/models/minicpm-o-5-5/) is OpenBMB's Apache-2.0 35.9B omni model that sees, listens, speaks, and calls tools; its GGUF and INT4 builds attach. [GroovaMusic](/models/groovamusic/) is Ant Ling's text-to-music model under the GroovaMusic Academic Research Licence.
- Meta's [Stem Fission](/models/stem-fission/) is an MIT music source-separation model that splits a song into vocals, bass, drums, and other instruments.
- [Weave-8B v0.1](/models/weave-8b-v0-1/) is an 8B CC-BY-NC-4.0 relational model built on Qwen3-Embedding-8B; [atlas-tts](/models/atlas-tts/) is a 945K-parameter Apache-2.0 English CPU voice.
- [Vidu-S3-VTuber](/models/vidu-s3-vtuber/) is DiffSynth-Studio's open-weight real-time VTuber video model under its community `other` licence. OpenGWM's [GWM-Elysium-v1](/models/minimax-h3/) and YiMu-VidGen's [YiMu-v1](/models/minimax-h3/) are LoRA adapters that attach as builds on MiniMax-H3.
- Five records left the 90-day window: the four CADRE multires variants (1 October) and Granite 4.2 8B (30 September).

## Watched, not catalogued

Hosted or weight-less announcements from the same bookmarks and list posts: Kimi K3.2 Flash (API and gateways; weights not released), Qwen-Image-3.5 (announced; no public Hugging Face weights repository resolved), Qwen-Audio-4-TTS (API via Aliyun only), MOSS-TTS-2.0-Pro-Preview (public API), and Muse Ember 1.1 (hosted on gateways). The LibreYOLO26 family (30 size and task repositories under LibreYOLO, Apache-2.0) needs a family and task-vocabulary pass, so it stays out for now. TheStageAI's TheWhisper is outside the 90-day window (October 2025); it is recorded in isocast-bevry's trial notes instead.

## Consumer coverage and checks

[Democratic-lingual](https://github.com/bevry-vibes/democratic-lingual) is updated: the speech table now maps **52 `task:speech-synthesis` roots** (22 direct candidates, 15 audio or speech-to-speech models, 15 wrong-language or component records), adding atlas-tts, LLaDA3.0-Live, and MiniCPM-o 5.5. Translation coverage remains **11 roots**.

The pull ran with `--refresh` against 50 authors and 124 seeds, 0 request failures. Clef reused 20 cached answers and accepted 16 tasks; all nine new roots have a task tag, summary, and licence. The five new builds attach to their bases, leaving 428 roots and 264 attached builds. The site is rebuilt and deployed from the same commit.
