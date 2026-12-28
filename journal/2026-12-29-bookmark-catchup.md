---
title: "Bookmark catch-up: 39 records from the last bookmark"
date: 2026-12-29
kind: catalogue
order: 33
summary: "Reading 3,136 bookmarks back to the last reviewed bookmark finds 39 open-weight records missed by the partial X fetch, including Hy4.1 Flash, Fish Realtime1-Mini, Matilda Quokka 1, AmphionLive, Dust, versorMT-EU10, and Clef 2. The catalogue holds 361 records."
---

The X API credits ran out during the 29 December sweep after 14 accounts, so the bookmarks were read in the browser. The local cache now holds **3,136 bookmarks** from newest back to the last bookmark reviewed on 3 December (tweet 2095387086178394508); 2,937 are newer than the 3 December cache. The full set is cached at `x-bookmarks/2026-12-29.json` outside the repository.

The pass adds **39 open-weight records**, bringing the catalogue to **361 records**. All are from cards, licence files, and announcement links in the bookmarks.

## Speech, translation, and audio

- The Fish Audio Realtime1-Mini stack adds [Realtime1-Mini Thinker](/models/realtime1-mini-thinker/) (35B-A3B speech-in text-out reasoning) and [Realtime1-Mini ATD](/models/realtime1-mini-atd/) (320 ms turn detection), both under the Fish Audio Community Licence 1.1.
- [Reverb-TTS](/models/reverb-tts/) is Software Mansion's 297M zero-shot voice-cloning model in 7 languages under CC-BY-NC-4.0; [versorMT-EU10](/models/versormt-eu10/) is its 45M, 10-language, 90-direction translation model under the Software Mansion AI Licence.
- [AmphionLive-1.0 0.6B](/models/amphionlive-1-0-0-6b/), [1.7B](/models/amphionlive-1-0-1-7b/), [4B](/models/amphionlive-1-0-4b/), and [9B](/models/amphionlive-1-0-9b/) are Apache-2.0 multilingual full-duplex speech interaction models; [Talker](/models/amphionlive-1-0-talker/) is their shared streaming speech-synthesis component, and [VoiceControl-9B](/models/amphionlive-voicecontrol-9b/) turns streaming speech into tool calls and on-screen text.
- [Inflect Atom v3](/models/inflect-atom-v3/), [Micro v3](/models/inflect-micro-v3/), and [Mini v3](/models/inflect-mini-v3/) are Apache-2.0 English multi-speaker TTS models from 157K to 34.31M parameters.
- [open-cuddle 4B](/models/open-cuddle-4b/) is an Apache-2.0 full-duplex speech research preview fine-tuned from Haru-4B.
- Speech recognition adds [Peel Listen 1](/models/peel-listen-1/) (Apache-2.0, under 100M parameters), [TinyASR](/models/tinyasr/) (Telegram, GPL-3.0, 75 languages), [Kirinki-110M](/models/kirinki-110m/) and [Kirinki-Global](/models/kirinki-global/) (Feanor Labs), [Odesa-1 Pro](/models/odesa-1-pro/), [Fast](/models/odesa-1-fast/), and [Mini](/models/odesa-1-mini/), [cohere-nano-redux](/models/cohere-nano-redux-1-58bit/) (Apache-2.0 distillation of Cohere Transcribe 2.0 Nano), and [Whistle](/models/whistle/) (Cactus Compute, Apache-2.0).
- [Qwen-Audio-3.1-Jev-Tiny](/models/qwen-audio-3-1-jev-tiny/) is the 0.93B CC-BY-NC-SA-4.0 sibling of Qwen Audio's decision model.

## Models, vision, and tools

- Tencent adds [Hy4.1 Flash](/models/hy4-1-flash/) (220B total, 12B active, Tencent Hy Licence, with its INT4 build) and the Apache-2.0 [WeMM-Ecom 0.8B](/models/wemm-ecom-0-8b/), [2B](/models/wemm-ecom-2b/), [4B](/models/wemm-ecom-4b/), [9B](/models/wemm-ecom-9b/), and [35B-A3B](/models/wemm-ecom-35b-a3b/) e-commerce multimodal family.
- [Matilda Quokka 1 40B](/models/matilda-quokka-1-40b/) is Maincode's Apache-2.0 Australian reasoning model built from two Qwen 27B bases. [Aion 1.0 Instruct 2.3B](/models/aion-1-0-instruct-2-3b/) is Microsoft's MIT-licensed small model.
- [Clef 2](/models/clef-2/) is Cloudflare's 56.8B Apache-2.0 multimodal decision model; [Granite Docling V2 2B](/models/granite-docling-v2-2b/) is IBM's Apache-2.0 document parser; [MiniT2I-B-16-MF-compact](/models/minit2i-b-16-mf-compact/) is a 315M MIT four-step text-to-image model.
- Sandflow's [Dust 2B](/models/dust-research-v1-2b/), [4B](/models/dust-research-v1-4b/), and [9B](/models/dust-research-v1-9b/) turn images or text into 3D code under CC-BY-NC-4.0.
- [Alderson v2](/models/alderson/) is Divergent Labs' Apache-2.0 4.54M-parameter streaming telemetry classifier.

## Not catalogued

Bookmarks also surfaced hosted launches with no open weights: Familiar-1 (27B full-duplex speech), Voxtral 3.1, Muse Video 2 and Image 2, FLUX 3.1 Image, and Hy3D 3.6 flash. Kimi K3.2 Flash is a hosted release, and MiniMax M4 still promises weights without publishing them. The Edge0-120B and 145B base repositories return HTTP 401 and were not added.

The watchlist now follows **AmphionLive** and **Sandflow** on Hugging Face, and 34 repositories joined `data/seed-models.json`. GPL-3.0 is classified as reciprocal, and `model_pipeline_exclusions` plus new overrides tag the untagged audio, decision, and security models.

## Consumer coverage

[Democratic-lingual](https://github.com/bevry-vibes/democratic-lingual) now maps **10 `task:translation` roots** (versorMT-EU10 is out of Indonesian scope) and **38 `task:speech-synthesis` roots**: 21 direct TTS candidates, 13 audio or speech-to-speech models, and 4 wrong-language or component records.
