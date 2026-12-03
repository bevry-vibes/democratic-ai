---
title: "Prelude 9B becomes the first Commons record"
date: 2026-12-04
kind: catalogue
order: 6
summary: "OpenEuroLLM's Prelude 9B meets the Commons tier: Apache-2.0 weights, released training data, training code, and logs. Trelis's Duplex Text 1 and Ant Ling's LemonDecider 4B Preview also enter; three older records leave the window."
---

[Prelude 9B](/models/prelude-base/) is the first model in the catalogue to meet the **Commons** tier. The OpenEuroLLM consortium released the 9B dense base model with its training data, training code and configuration, W&B logs, evaluation results, and intermediate checkpoints under Apache-2.0. It was trained on Leonardo (CINECA) for about 10T tokens across 35 languages, follows the Qwen 3 architecture, and extends from a 4K context to 256K.

The tier is evidence-backed rather than inferred. Hugging Face metadata cannot show that the data and code are open, so the record carries a manual openness override citing the model card, the announcement, the training code repository, and the data collection and packing repositories. The pre-annealing data is released; the annealing data is still being packed. The model is a base checkpoint, not an assistant: it has no instruction tuning, alignment, or safety filtering.

## Also new

- [Duplex Text 1](/models/duplex-text-1/) is Trelis's live full-duplex text and tool-calling backbone, adapted from Qwen3.5-4B with an 80 ms streaming step. The custom base licence keeps it Shared.
- [LemonDecider 4B Preview](/models/lemondecider-4b-preview/) is Ant Ling's LemonJev decision model on Qwen3.5-4B, Apache-2.0. It answers typed decision questions rather than generating prose.

## Window

Three records leave the 90-day window: **Higgs TTS 3 4B** (June), and **LLaDA Image** and **LLaDA Image Turbo** (August). The catalogue holds 298 records.

MiniMax M4 is a hosted release with weights promised, not published; it stays in the watchlist journal rather than the catalogue.
