---
title: "Amazon Ergo, Cactus Mirage, and a December speech wave"
date: 2026-12-03
kind: catalogue
order: 2
summary: "Twenty-three new records from the 3 December sweep, led by Amazon Ergo, Cactus Mirage, Sperid Idol, and a speech wave from Qwen, Tencent, Trelis, Sahil Mahendrakar, and VelvetVoice. Ming-Image 0.1 folds into 0.2, and six older records leave the 90-day window."
---

The 3 December sweep covered all six sources: 839 Hugging Face items across 42 authors, 1,013 posts from the 56 accounts on the X list, 99 GitHub releases, 2,000 dated sitemap pages, 65 blog entries, and 63 datasets. The catalogue now holds 296 records. Twenty-three are new.

## Amazon Ergo opens the US frontier

[Amazon Ergo](/models/ergo/) is Amazon's 1.1T-parameter model with 55B active per token, built for software engineering and long-running agent work. The weights are downloadable under the Amazon Ergo Open-Weights License, a custom licence that permits use, modification, and sale but requires a separate agreement for a model-as-a-service business above US$20 million in annual revenue. It also carries an acceptable-use policy. The licence is not SPDX, so it reads NOASSERTION, and the tier is Shared because the terms are conditional.

Ergo is the first US open-weight release in some time to lead the open field on agentic coding benchmarks. The card and the launch blog are the evidence; the record does not claim training-data openness.

## Small vision models with real reach

- [Cactus Mirage](/models/mirage/) is a 22 MB vision model for on-device scene description, object detection, OCR, segmentation, spatial relations, and structured extraction in one pass. Apache-2.0.
- [Sperid Idol](/models/idol/) turns one photo into up to a million 3D Gaussian splats in about two seconds on a 7.2 GB consumer GPU. Apache-2.0.
- [Xiaomi-Lens-0](/models/xiaomi-lens-0/) is Xiaomi Research's 4B visual-grounding and segmentation model, built on Qwen3.5-4B. Apache-2.0.
- [Unlimited SVG](/models/unlimited-svg/) is Baidu's 3.3B model that reconstructs an image as editable SVG by understanding objects, outlines, colours, and their relations. MIT.
- [Ming-Image 0.2 Design](/models/ming-image-0-2-design/) and [Design-Layer](/models/ming-image-0-2-design-layer/) are Ant Ling's 6B visual-design generator and its finer layer-decomposition companion. MIT. The 0.1 Design and Design-Layer pages fold into these records as previous releases.

## The speech wave

- [Qwen-Audio-3.1-Jev](/models/qwen-audio-3-1-jev/) is Qwen's 34.8B audio decision model, built on the Qwen3.5-35B-A3B backbone. It answers typed choice, yes/no, and score questions over audio without generating text. The licence is CC-BY-NC-SA-4.0, so the record is Shared and non-commercial.
- [VelvetVoice](/models/velvetvoice/) is a one-step flow-matching text-to-speech model with voice cloning, text-prompted voices, and 60x–600x realtime synthesis on GPU. CC-BY-4.0.
- [Earlybird](/models/earlybird-29m/) is Sahil Mahendrakar's 29M predictive streaming speech-to-text model, fine-tuned from Moonshine Tiny. It predicts a word a median of 90 ms before the speaker finishes it. MIT.
- [Paradee 1.3](/models/paradee-8m-v1-3/) is an 8M multilingual text-to-speech model distilled from Kokoro-82M, speaking English, Hindi, French, and Spanish on CPU. Apache-2.0.
- [Hy-MT3](/models/hy-mt3-30b-a3b/) is Tencent's 30B-parameter (3B active) translation MoE covering more than 90 languages. Apache-2.0.
- [OmniEVIE-4B](/models/omnievie-4b/) is Tencent's multi-vector embedding model for text, image, visual-document, video, and tool retrieval. Apache-2.0.
- [WeMM-Video-35B-A3B](/models/wemm-video-35ba3b/) is Tencent's bilingual audio-visual model for joint video, audio, image, and text understanding. Apache-2.0.
- [WePocketModel 1.0 4B](/models/wepocketmodel1-0-4b/) is Tencent's on-device vision-language model combining generation, multimodal embedding, and structured decisions. Apache-2.0.

## Agents, decisions, and retrieval

- [DR Tulu 2](/models/dr-tulu2-4b/) is Ai2's 4B deep-research agent, trained with the DR-Anything framework in simulated search environments. The datasets and code are released under Apache-2.0.
- [SingVL S1 27B](/models/singvl-s1-27b/) is Ant Ling's 27B multimodal decision model for typed choices, yes/no propositions, and scored ratings over text and up to four images. Apache-2.0.
- [Skill-Venus Embedding 0.6B](/models/skill-venus-embedding-0-6b/) is Ant Ling's embedding model for agent-oriented skill search, trained on the released Skill-Venus data. Apache-2.0.
- [ZwZ2 27B Qwen3.8](/models/zwz2-27b-qwen3-8/) is Ant Ling's visual-reasoning model rebased on Qwen3.8-27B. The card declares no licence, so the licence stays unknown while the weights are downloadable.
- [OCR Decision 0.8B](/models/ocr-decision-0-8b/) is a 0.8B decision model for pre-OCR page triage, PDF text-layer auditing, and post-OCR verification in one forward pass. Apache-2.0.
- [Iris Content Guard](/models/iris-content-guard/) and [Iris Cyber Probe](/models/iris-cyber-probe/) are Reflection's Apache-2.0 safety classifier and Beam activation probe.
- [Mistral Multimodal Embed 1B](/models/mistral-multimodal-embed-1b/) is Mistral's 1.24B Clipstral dual encoder for multilingual text, image, and video retrieval. Apache-2.0.

## Builds, folds, and the window

- Ant Ling's **Qwen3.8-27B-UBTree** is a speculative-decoding draft model, not a standalone service. It attaches to [Qwen3.8-27B](/models/qwen3-8-27b/) as a build.
- **Ming-Image 0.1 Design** and **0.1 Design-Layer** fold into the 0.2 records with redirects.
- The Underdog records return under the **LoyalAI** Hugging Face org after the lab moved from **ConwayResearch**. The stable model ids and X handles are unchanged.
- Six records leave the catalogue: **GLM-5.2**, **Qwen-Drive 1.0 4B**, **UI-Venus 2.9B**, and **DSV4 Flash Vision** leave the 90-day window, while the two **Ming-Image 0.1** pages fold into 0.2. Three metadata-touched older repositories — **ARGenSeg-8B**, **Ornith-1.5-397B**, and **Trelis/tara** — carry `status:out-of-window` and did not become pages.

The review-model credential still returns HTTP 401, so the new records were tagged through `model_overrides` from their cards and licences. The X API was used only for the list snapshot and the cached timeline; the bookmark review used OpenCode Browse, and the 200 most recent bookmarks are cached outside the repository.
