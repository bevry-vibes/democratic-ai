---
title: "December 8: Cohere Transcribe, Ling-3.2-flash, and the list grows to 62"
date: 2026-12-08
kind: catalogue
order: 10
summary: "The 8 December sweep adds Cohere's Transcribe 2.0 and Nano, Ant Ling's Ling-3.2-flash and LingDT Decision Fast, Trelis's Cluas and Duplex Text 2, and Qwen Audio's Search-ASR. The X list grows to 62 members."
---

The 8 December pull covered 899 Hugging Face items across 43 authors, 1,147 posts from the 62 accounts on the X list, 109 GitHub releases, 2,062 dated sitemap pages, 1,177 papers, and 76 datasets. The catalogue now holds **310 records**.

## Cohere Transcribe 2.0 and Nano

[Cohere Transcribe 2.0](/models/cohere-transcribe-2-0/) and [Transcribe 2.0 Nano](/models/cohere-transcribe-2-0-nano/) are Apache-2.0 speech-recognition models at 2B and sub-1B. They add word-level timestamps, language detection, verbatim/clean output, and strong noisy-audio and code-switching performance. The vLLM packages attach as builds. Cohere joins the watchlist and the X list.

## Ant Ling

[Ling-3.2-flash](/models/ling-3-2-flash/) is the 560B-parameter (25B active) open-weight multimodal model for long documents, codebases, planning, and tool use. MIT.

[LingDT Decision Fast 1.0](/models/lingdt-decision-fast-1-0/) is Ant Digital's non-autoregressive decision model on Ling-3.0-tiny, for structured extraction and agent routing. The weights are open, but the repository declares no licence, so the record reads unknown.

## Trelis

[Cluas](/models/cluas/) is a 2.0B Irish and English ASR model fine-tuned from Qwen3-ASR-1.7B, with full Irish orthography and automatic language detection. Apache-2.0. The MLX and 4-bit builds live in the same repository.

[Duplex Text 2](/models/duplex-text-2/) is the next live, streaming 80 ms multilingual full-duplex text and tool-calling backbone, adapted from Qwen3.5-4B.

## Qwen Audio

[Search-ASR](/models/search-asr/) is a 31.7B entity-aware speech agent that searches the web to verify names and long-tail spellings while transcribing. Apache-2.0.

## Builds and the window

- **Majorana 1** is Inkling-2-Mini at 1.716 bits per weight, so it attaches to [Inkling 2 Mini](/models/inkling-2-mini/) as a quantized build.
- Cohere's vLLM packages attach to the Transcribe records.
- Older Cohere repositories (Transcribe 03-2026, the Arabic Transcribe, North Small Translate, North Micro Vision, and the Tiny Aya family) carry `status:out-of-window` and do not get pages.

## X list

The list grew from 59 to **62 members**: **Cohere**, **HappyWan_AI**, **OpenEuroLLM**, and **Arena** joined; **Alibaba_Wan** left. Wan's account moved to HappyWan_AI, so the watchlist follows the new handle. OpenEuroLLM is the European consortium behind Prelude 9B; Arena returns as an evaluation member.
