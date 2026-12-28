---
license: other
license_name: no-anthropic-license-v1.0
license_link: https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B/blob/main/LICENSE-NAL.txt
base_model: meta-models/Muse-Glimmer-1.5-30B
pipeline_tag: text-generation
thumbnail: https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B/resolve/main/assets/puli1.5-card.png
tags:
  - loyal
  - ternary
  - conversational
  - tool-use
  - reasoning
---

<div align="center">

<img src="https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B/resolve/main/assets/puli1.5.png" alt="Puli 1.5, a felted white dog in a long corded coat and a rainbow collar" width="280">

# Loyal Puli 1.5

by [Loyal AI](https://loyal.ai/) · [Model Overview](https://loyal.ai/puli1.5)

### A 30B ternary model for local AI and personal assistants. A 6.9 GB download.

**27.85B parameters · 131K context · Ternary weights · Thinking and tool calls · Text only**

[Benchmarks](#benchmarks) · [Quick start](#quick-start) · [Size](#size)

</div>

<a href="https://loyal.ai/puli1.5"><img src="https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B/resolve/main/assets/puli1.5-card.png" alt="Loyal Puli 1.5 vs Muse Glimmer 1.5 30B on six tests: 6.9 GB against 55.7 GB, with 92% of the full scores and better than Loyal Puli on all six" width="100%"></a>

Loyal Puli 1.5 is a ternary build of Meta's Muse Glimmer 1.5 30B. The first [Loyal Puli](https://huggingface.co/LoyalAI/Loyal-Puli-30B)
was built on Muse Glimmer 30B; Puli 1.5 moves to the newer Muse Glimmer 1.5 at the same size. Almost every weight is stored as -1, 0 or +1, so the
language model, tokenizer and chat template come to 6.9 GB, **8 times smaller** than the same model at 16 bits
(55.7 GB).

- **Better than Puli on all seven tests below**, by up to 27 points. The biggest gain is on tasks that need several
  tool calls at once: 91.0, against 64.0 for Puli and 92.0 for the full model.
- **Close to the full model on tool use:** it keeps 99% and 95% of its score on our two tool calling tests, and 90% on
  average across all seven.
- **Made for assistant work:** it calls tools through its chat template and thinks before it answers, at a strength
  you choose, across a 131K-token context.

## Benchmarks

We ran Muse Glimmer 1.5 at 16 bits and Puli 1.5 in the same harness, with the same prompts and seeds, and let every
answer run to 64K tokens. "Kept" is Puli 1.5's score as a share of the full model's.

| Capability | Benchmark | Muse Glimmer 1.5 30B | Loyal Puli (on Muse Glimmer 30B) | Loyal Puli 1.5 (on Muse Glimmer 1.5 30B) | Kept |
|---|---|---:|---:|---:|---:|
| Many tool calls at once | Underdog Tool Bench* | 92.0 | 64.0 | **91.0** | 99% |
| Tool calling | Underdog Bench* | 91.7 | 78.3 | **87.5** | 95% |
| Instruction following | IFEval | 93.7 | 84.3 | **88.2** | 94% |
| Solving user problems | [τ²-bench](https://github.com/sierra-research/tau2-bench/tree/v0.2.0) | 91.0 | 80.6 | **82.4** | 91% |
| Writing code | [HumanEval+](https://github.com/evalplus/evalplus) | 93.9 | 76.2 | **82.9** | 88% |
| Reasoning through long stories | MuSR | 79.4 | 61.8 | **65.5** | 83% |
| Completing tasks | [τ³-bench](https://github.com/sierra-research/tau2-bench/tree/v1.0.1), banking included | 81.8 | 62.0 | **66.3** | 81% |

\* Our own tests, made from BFCL tasks: 120 across five kinds of tool use, and 100 that each need several calls.

Puli's scores are as published on [its card](https://huggingface.co/LoyalAI/Loyal-Puli-30B), where it was compared with
its own base, Muse Glimmer 30B.

<details>
<summary><strong>How each test was scored</strong></summary>

- **τ²-bench** v0.2.0: 278 airline, retail and telecom tasks, one graded attempt each. Puli 1.5 solved 229, the full
  model 253.
- **τ³-bench** v1.0.1 with banking: 374 tasks. Puli 1.5 solved 248, the full model 306. Banking task 5 is left out for
  both models, as on Puli's card.
- **Underdog Bench**: 24 BFCL cases each of simple, multiple, parallel, parallel multiple and irrelevance. Puli 1.5
  passed 105 of 120, the full model 110.
- **Underdog Tool Bench**: 62 parallel and 38 parallel multiple BFCL cases. Puli 1.5 passed 91 of 100, the full model 92.
- **IFEval**: prompt-level loose accuracy on 541 prompts.
- **MuSR**: the average of its three sections, 756 questions.
- **HumanEval+**: EvalPlus 0.3.1, 164 tasks. Puli 1.5 passed 136, the full model 154.

An empty reply counts as a failure.

</details>

## What you need

| | Run it packed | GGUF | Unpack it for vLLM |
|---|---|---|---|
| Best for | Trying it on one machine | llama.cpp and the apps built on it | Serving an API |
| Hardware | A Mac with Apple silicon, or one CUDA GPU | CPU or GPU | A GPU setup that fits the 16-bit model |
| Disk | 6.9 GB | 7.6 to 29.6 GB | 6.9 GB, plus 56 GB for the unpacked copy |

The packed runners are what keep Puli 1.5 small. On a Mac, a short chat peaked at 9.6 GB of memory; on an H200, at 7.4
GB of GPU memory. The GGUF files are in [LoyalAI/Loyal-Puli-1.5-30B-GGUF](https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF).
Its ternary TQ1_G file keeps the packed weights at 7.6 GB and runs on llama.cpp with the patch in that repo. The
standard GGUF files and the vLLM route store the weights unrotated, as normal numbers, so they take more room.

## Quick start

```bash
hf download LoyalAI/Loyal-Puli-1.5-30B --local-dir Puli1.5
```

### On a Mac

`puli_mlx.py` runs the packed weights on Apple silicon, with the ternary weights kept at 2 bits each in memory.

```bash
pip install mlx-lm
python Puli1.5/puli_mlx.py 'Answer in one sentence. Why does ice float?'
```

On an M5 Max it wrote 54 tokens a second after a 0.5-second first token, for a 94-token reply to a 163-token prompt,
with 9.6 GB of peak memory. On our two test prompts its greedy output matched the 16-bit model's token for token.

`--strength` sets reasoning strength, `--max-tokens` caps the reply, and `--file` reads the prompt from a file. It
always takes the top token unless you raise `--temperature`.

### Run it packed on CUDA

`chat.py` runs the packed weights directly on one CUDA GPU. It needs Python 3.11 or newer, PyTorch, safetensors,
Triton and a Transformers release with Muse Glimmer 1.5 support.

```bash
python Puli1.5/chat.py 'Answer in one sentence. Why does ice float?' --strength low --max-tokens 512
```

<details>
<summary><strong>Options, and what happens when it repeats itself</strong></summary>

- `--strength` sets reasoning strength: `low`, `medium`, `high` or `xhigh`. The default here is `low`.
- `--max-tokens` caps the reply. Without it, the reply can use the rest of the 131,072-token context.
- `--file prompt.txt` reads the prompt from a file.
- `--prefill` sets how many prompt tokens go through the model at once. The default is 1,024.
- `--raw` prints the whole output, reasoning and special tokens included. Otherwise `chat.py` prints only the final
  answer.

`chat.py` checks every file against `SHA256SUMS` before it loads. It decodes greedily and holds the answer back until
it's complete. If the output falls into an exact loop, it rewinds, bans the token that led into the repeat and
continues. After five repairs, or if a loop crosses a message boundary, it retries the reply once, sampling from the top
32 tokens at temperature 0.8 with a fixed seed. Prompts that ask for literal repetition skip this check.

The packed runner calls PyTorch's internal FlashAttention operators, which can change between PyTorch releases. We
built it with PyTorch 2.14, Transformers 5.25.1 and Triton 3.8 on an H200.

</details>

### Serve it with vLLM

Unpack it to a standard 16-bit folder that vLLM can load. Unpacking needs 56 GB of free disk on top of the download. It
checks every file against `SHA256SUMS` first, then runs on the CPU, or on a GPU if you add `--device cuda`.

```bash
pip install torch safetensors
python Puli1.5/unpack.py ./Puli1.5-bf16
```

Then start the server:

```bash
vllm serve ./Puli1.5-bf16 \
  --served-model-name puli1.5 \
  --language-model-only \
  --max-model-len 131072 \
  --host 127.0.0.1
```

Lower `--max-model-len` if the KV cache doesn't fit. Then call the OpenAI-compatible API at `http://127.0.0.1:8000/v1`:

```bash
curl http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "puli1.5",
    "messages": [{"role": "user", "content": "Answer in one sentence. Why does ice float?"}],
    "chat_template_kwargs": {"reasoning_effort": "low"}
  }'
```

The defaults in `generation_config.json` are temperature 1.0, top-p 0.95 and top-k 64. Reasoning strength is `xhigh`
unless you set `reasoning_effort` per request with `chat_template_kwargs`. It accepts `low`, `medium`, `high` and
`xhigh`.

## Size

| Part | Stored as | Loyal Puli 1.5 | At 16 bits |
|---|---|---:|---:|
| 312 attention and MLP projections, 24.99 billion weights | Ternary | 5.59 GB | 49.97 GB |
| Key and value projections | 4-bit | 0.10 GB | 0.35 GB |
| Output head | 4-bit | 0.71 GB | 2.69 GB |
| Token embeddings | 3-bit | 0.55 GB | 2.69 GB |
| Normalization weights, tokenizer and loaders | BF16 and text | 0.03 GB | 0.03 GB |
| **Total** | | **6.98 GB** | **55.74 GB** |

The ternary projections are the query, attention output, attention gate and the three MLP projections in all 52
layers. Each group of 128 weights has one logarithmic scale and eight two-bit gains, and every matrix is stored in a
rotated basis.

The files use the `glimmer-ternary-v1` format, which only the loaders in this repository read. Keep them in one folder.
The build is recorded as stage `sustain_0006` in `pack.json`. Sizes are on disk, in decimal gigabytes.

## License

Loyal’s modifications to the model weights are licensed under the [No Anthropic License v1.0 (NAL)](./LICENSE-NAL.txt).

**Anthropic restrictions (Section 11).** Anthropic and its subsidiaries may not use, reproduce, modify, or distribute
Puli 1.5 under this license. You may not do so on their behalf. You may not knowingly integrate Puli 1.5 with Anthropic
products in automated workflows, supply weights or checkpoints to Anthropic or its products, or use Puli 1.5, its
weights, or its outputs to train, evaluate, or improve those products. This includes Claude and Claude Code. You may
offer independent model choices subject to Section 11.

**Attribution (Section 10).** For the original release, display **Powered by Loyal Puli 1.5 by [Loyal](https://loyal.ai)**.
For modified versions, display **Based on Loyal Puli 1.5 by [Loyal](https://loyal.ai)** and identify your changes.
See Section 10 for API and unattended use requirements.

The original base model [**Muse Glimmer 1.5 30B**](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) by Meta
remains under the [Apache License 2.0](./LICENSE). Meta's usage policy for Muse Glimmer 1.5 is in
[USAGE_POLICY.md](USAGE_POLICY.md). We changed the weights and left out the vision parts.
