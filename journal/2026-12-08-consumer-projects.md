---
title: "The sweep now reads the translation and speech comparisons"
date: 2026-12-08
kind: site
order: 20
summary: "translation-comparison-en-id and tts-comparison are now part of every sweep. Neither has a commit since the 8 December sweep, so no records changed; the translation project's November run measured the eight translation roots already in the catalogue."
---

The recurring sweep now pulls and reads two consumer projects before it starts: `translation-comparison-en-id` and `tts-comparison`. They are where the catalogue's translation and speech records get used, so a model that wins there should not have to be rediscovered on Hugging Face.

## What they contributed this time

- **translation-comparison-en-id** measured the catalogue's eight translation roots on 14 November. Six were scored on the same 78-segment set: NLLB-200 distilled 600M and 1.3B, SeamlessM4T v2, both OPUS-MT directions, and MADLAD-400 3B. The 3.3B NLLB and 10B MADLAD runs were blocked by the 16 GB machine. The project's current recommendation is a hosted Qwen3 235B route, which is a gateway choice, not a new weights release.
- **tts-comparison** chose Higgs Audio v3 4B for the Sumba Bisa word audio on 9 September; it runs on Apple Silicon through mlx-audio. Its release is outside the 90-day window, so it stays a finding rather than a record. The eliminated models are notes for the same reason.

Neither repository has a commit since the 8 December sweep, so the catalogue stays at **310 records**. This entry records the new source, not a catalogue change.
