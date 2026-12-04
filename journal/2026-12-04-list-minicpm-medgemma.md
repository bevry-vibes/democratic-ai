---
title: "List check: MiniCPM5 and MedGemma 2 join the catalogue"
date: 2026-12-04
kind: catalogue
order: 9
summary: "The second list pass caught OpenBMB's Apache-2.0 MiniCPM5 and Google's gated MedGemma 2 pair. PaddleOCR-VL-1.8 is outside the 90-day window, Mistral Crashtral is hosted, and Hy-Embodied-Apexio is robotics with an unclear root licence."
---

The list's later posts carried three more open-weight releases worth cataloguing.

## MiniCPM5-15B-A2.5B

[MiniCPM5-15B-A2.5B](/models/minicpm5-15b-a2-5b/) is OpenBMB's 15B-parameter model with 2.5B active, built for on-device agents with long context and tool calling. Apache-2.0. The card lists the UltraData mixture used for training, but the record stays Shared because the training code is not released as a standalone artifact.

## MedGemma 2

[MedGemma 2 E4B](/models/medgemma-2-e4b-it/) and [MedGemma 2 26B-A4B](/models/medgemma-2-26b-a4b-it/) are Google's medical multimodal releases under the custom Health AI Developer Foundations licence. Both are gated on Hugging Face, so the records carry `status:gated` and read `other` for the licence. They are open-weight, not OSI open-source.

## Seen but not added

- **PaddleOCR-VL-1.8** is Apache-2.0 and was announced on 3 December, but its repository dates from 31 August, outside the 90-day window. It is a candidate for a re-check rather than a new record.
- **Mistral Crashtral** (Crash Dynamics) is a hosted physics model; no public weights repository was found.
- **Tencent Hy-Embodied-Apexio-1.0** is a robotics release whose root repository carries no licence; the variant checkpoints are Apache-2.0. It needs a curatorial pass before a record.

The catalogue now holds **303 records**. The X list remains at 59 members.
