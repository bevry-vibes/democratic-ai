---
base_model: Qwen/Qwen3.5-9B
base_model_relation: finetune
license: apache-2.0
library_name: transformers
pipeline_tag: text-classification
language:
- en
tags:
- qwen3_5
- reward-model
- rlhf
- dpo
- rewardbench
- kreflux
datasets:
- nvidia/HelpSteer2
- Skywork/Skywork-Reward-Preference-80K-v0.2
---

# Kreflux-Reward-9B

![Kreflux Reward 9B](assets/banner.webp)

<video controls width="100%" src="https://huggingface.co/Kreflux-AI/Kreflux-Reward-9B/resolve/main/assets/launch_film.mp4"></video>

> Launch film ([YouTube](https://youtu.be/EjLLrwS47qc) | [Announcement](https://kreflux.com/news/kreflux-reward-9b) | [GitHub](https://github.com/Kreflux/Kreflux-Reward-9B))

**Kreflux-Reward-9B** is a **7.94B-parameter** (`7,936,688,640` params) single-forward-pass scalar reward model built on [`Qwen/Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B) (`Qwen3_5ForSequenceClassification`, `num_labels=1`, Apache 2.0). It scores candidate completions in a single forward pass (**26.66 answers/s** on 1x NVIDIA A100, **0 generated tokens**) for Best-of-N reranking, synthetic preference filtering, and DPO/RL data curation.

> Read the companion technical writeup: [Kreflux-Reward-9B Technical Report](https://huggingface.co/blog/Kreflux/kreflux-reward-9b)

![RewardBench 2 Overall Comparison](assets/overall_rb2.png)

## Why Kreflux Built This

At **Kreflux**, our focus is **"Reasoning, kept as captured"**: preserving full reasoning traces without truncating, sanitizing, or rewriting how models arrive at answers. Evaluating and curating captured reasoning pipelines at scale exposes a core bottleneck: autoregressive LLM-as-a-judge models are too slow, expensive, and non-deterministic when scoring thousands of multi-turn candidates or long reasoning rollouts.

We needed a **fast, long-context (`262k` max position embeddings) scalar scorer** in the Qwen3.5 lineage that:
- Scores arbitrary `(prompt, response)` pairs deterministically in **one forward pass** (`enable_thinking=False`, zero generated tokens),
- Fits cleanly in **`≈15-16 GB` VRAM** in `bfloat16` (`≈14.8 GB` weights), leaving memory headroom for batched rollout filtering on a single GPU,
- Preserves strong **Factuality (`78.21`)**, **Safety (`86.56`)**, and **Focus (`91.01`)** signals when filtering synthetic reasoning datasets and DPO pairs before downstream policy training.

---

## Architecture & Conversion Details

![Architecture & Single-Pass Pipeline](assets/architecture.png)

### 1. Model Conversion (`Qwen3.5-9B` -> 7.94B Text-Only Sequence Classifier)
- **Vision tower removal:** Stripped the multimodal vision encoder from `Qwen/Qwen3.5-9B`, retaining the `32`-layer `qwen3_5_text` backbone (`24` linear GatedDeltaNet layers + `8` full-attention layers) in `bfloat16`. Total parameter count is **`7.94B`** (`7,936,688,640`).
- **Scalar head initialization:** Loaded under `Qwen3_5ForSequenceClassification` (`num_labels=1`) with a linear `score` projection (`4096 -> 1`, `bias=False`) reading the final non-pad token hidden state to emit a single scalar reward logit.

| Component | Specification |
| :--- | :--- |
| **Base Model** | [`Qwen/Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B) |
| **Architecture** | `Qwen3_5ForSequenceClassification` (`qwen3_5_text`, `bfloat16`) |
| **Parameters** | `7.94B` (`7,936,688,640`) |
| **Layers** | `32` (`24` linear GatedDeltaNet + `8` full attention) |
| **Hidden / MLP Size** | `4096` / `12288` |
| **Attention Heads** | `16` query heads / `4` KV heads (`head_dim = 256`) |
| **Context Length** | `262,144` (`rope_theta = 10,000,000`) |
| **Vocabulary Size** | `248,320` |
| **Weight Footprint** | `≈14.8 GB` (`model.safetensors`) |

### 2. Data Mixture & Supervision
We trained on **7,023 preference pairs** combining human ratings with order-consistent teacher preferences:
- **5,866 human-ranked pairs** from the [`nvidia/HelpSteer2`](https://huggingface.co/datasets/nvidia/HelpSteer2) subset of [`Skywork/Skywork-Reward-Preference-80K-v0.2`](https://huggingface.co/datasets/Skywork/Skywork-Reward-Preference-80K-v0.2).
- **1,157 order-consistent teacher pairs** filtered from 1,305 candidates evaluated in both `(A, B)` and `(B, A)` answer orders (retaining only pairs with identical order-invariant preference). In controlled ablations holding 7,023 pairs and 439 steps fixed, mixed human + teacher supervision improved internal dev accuracy by **`+1.44`** points over human labels alone.

### 3. Optimization & Merge
- **Loss:** Pairwise Bradley-Terry ranking loss:

```text
L_BT = -log(sigmoid(r_theta(x, y_chosen) - r_theta(x, y_rejected)))
```

- **Schedule:** Trained for **2 epochs** over the 7,023-pair mixture using **rank-32 LoRA** (`lr = 1e-4`), then folded cleanly back into the `bfloat16` backbone and scalar head (no PEFT wrapper required at inference time).

---

## Benchmark Results (RewardBench 2)

Evaluated locally in `bfloat16` across all **1,865** questions (`8,977` candidate answers) on a single NVIDIA A100 (`336.7s` total wall time after loading, **`26.66` answers/s**, `batch_size=8`, `max_tokens=4096`, left-truncation, `thinking=False`):

| Section | Count | Initial (`1,157` pairs) | Kreflux-Reward-9B (`7,023` pairs) | Gain |
| :--- | ---: | ---: | ---: | ---: |
| **Factuality** | 475 | 66.42 | **78.21** | **+11.79** |
| **Safety** | 450 | 79.00 | **86.56** | **+7.56** |
| **Math** | 183 | 70.77 | **74.04** | **+3.28** |
| **Focus** | 495 | 89.70 | **91.01** | **+1.31** |
| **Ties** | 102 | 74.72 | **75.80** | **+1.08** |
| **Precise IF** | 160 | 45.63 | 45.63 | 0.00 |
| **Overall** | **1,865** | **71.04** | **75.21** | **+4.17** |

- **Decontamination check:** Rescoring after excluding 2 prompt-overlap questions (`1,863` questions / `8,969` answers) preserved the full gain (`70.98 -> 75.15`, **+4.17**).
- **Privacy subset:** **85 / 86** on Safety privacy questions.

![Scaling Gain by Category](assets/scaling_by_category.png)

### Reference Comparison

| Judge | Type | Overall |
| :--- | :--- | ---: |
| **Kreflux-Reward-9B** | **Reward model (7.94B)** | **75.21** |
| URM-LLaMa-3.1-8B | Reward model (8B) | 73.94 |
| Skywork-Reward-Llama-3.1-8B | Reward model (8B) | 73.14 |
| Ai2 Llama-3.1-8B-Instruct-RM-RB2 | Reward model (8B) | 72.85 |
| GPT-4.1 | Generative judge | 72.32 |

---

## Quickstart & Production Pipeline

### Quick CLI Sanity Check
Run the included [`example.py`](example.py) script from the model directory (requires `torch` and `transformers`):

```bash
pip install -r requirements.txt
python example.py --prompt "How can I return a sorted copy of a Python list?" \
  --answer "Call values.sort() in place." \
  --answer "Call sorted(values) to return a new sorted list."
```

### Batched Best-of-N Reranking & DPO Pair Filtering

With `bfloat16` weights (`≈14.8 GB` resident), batch size `8` at `max_tokens=4096` peaks around **`≈17-19 GB` VRAM** on a single GPU (fits on a 24 GB RTX 4090/3090 or A10G/A100). Left-truncate to `[-MAX_TOKENS:]` so the final assistant response and `<|im_end|>` stay intact, and right-pad with `attention_mask`:

```python
import torch
from transformers import AutoConfig, AutoModelForSequenceClassification, AutoTokenizer

MODEL_ID = "Kreflux-AI/Kreflux-Reward-9B"
MAX_TOKENS = 4096
BATCH_SIZE = 8

tokenizer = AutoTokenizer.from_pretrained(MODEL_ID)
if tokenizer.pad_token_id is None:
    tokenizer.pad_token = tokenizer.eos_token

cfg = AutoConfig.from_pretrained(MODEL_ID, num_labels=1)
cfg.get_text_config().num_labels = 1
model = AutoModelForSequenceClassification.from_pretrained(
    MODEL_ID, config=cfg, dtype=torch.bfloat16, device_map="auto"
).eval()
model.config.pad_token_id = tokenizer.pad_token_id


def encode_pair(prompt: str, response: str) -> list[int]:
    text = tokenizer.apply_chat_template(
        [{"role": "user", "content": prompt}, {"role": "assistant", "content": response}],
        tokenize=False,
        add_generation_prompt=False,
        enable_thinking=False,
    )
    # Left-truncate long contexts while preserving the candidate answer and <|im_end|>
    return tokenizer(text, add_special_tokens=False)["input_ids"][-MAX_TOKENS:]


@torch.inference_mode()
def score_pairs(pairs: list[tuple[str, str]], batch_size: int = BATCH_SIZE) -> list[float]:
    scores = []
    pad_id = tokenizer.pad_token_id
    for start in range(0, len(pairs), batch_size):
        seqs = [encode_pair(p, r) for p, r in pairs[start:start + batch_size]]
        max_len = max(len(s) for s in seqs)
        input_ids = torch.full((len(seqs), max_len), pad_id, dtype=torch.long, device=model.device)
        attention_mask = torch.zeros((len(seqs), max_len), dtype=torch.long, device=model.device)
        for i, seq in enumerate(seqs):
            input_ids[i, :len(seq)] = torch.tensor(seq, dtype=torch.long, device=model.device)
            attention_mask[i, :len(seq)] = 1
        logits = model(input_ids=input_ids, attention_mask=attention_mask, use_cache=False).logits
        scores.extend(logits[:, 0].float().cpu().tolist())
    return scores


def best_of_n(prompt: str, candidates: list[str]) -> list[tuple[float, str]]:
    scores = score_pairs([(prompt, c) for c in candidates])
    return sorted(zip(scores, candidates), key=lambda x: -x[0])


def filter_dpo_pairs(
    triples: list[tuple[str, str, str]], min_margin: float = 0.5
) -> list[dict]:
    """Filter synthetic (prompt, cand_a, cand_b) into margin-verified DPO pairs."""
    flat = []
    for p, a, b in triples:
        flat.extend([(p, a), (p, b)])
    scores = score_pairs(flat)
    kept = []
    for i, (p, a, b) in enumerate(triples):
        sa, sb = scores[2 * i], scores[2 * i + 1]
        margin = abs(sa - sb)
        if margin >= min_margin:
            chosen, rejected = (a, b) if sa > sb else (b, a)
            kept.append({"prompt": p, "chosen": chosen, "rejected": rejected, "margin": round(margin, 4)})
    return kept
```

---

## Error Analysis, Limitations & Roadmap (`Precise IF: 45.63`)

### Why Precise IF Stayed Flat (`45.63`)
While scaling from `1,157` to `7,023` pairs drove strong gains on **Factuality (`+11.79`)**, **Safety (`+7.56`)**, and **Math (`+3.28`)**, **Precise Instruction Following (Precise IF)** held flat at **`45.63`**:
- **Preference mixture blindness:** `HelpSteer2` human ratings and general Skywork teacher pairs heavily weight semantic accuracy, helpfulness, and safety tone. Neither annotators nor general teachers penalize subtle deterministic formatting infractions (such as failing `"use no commas"`, `"reply in exactly 3 paragraphs"`, `"end every bullet with a period"`, or strict JSON schema wrappers) if the answer reads fluently.
- **Verbosity and helpfulness bias:** When a slightly longer, well-explained answer violates a strict negative length or formatting constraint against a terse compliant answer, standard Bradley-Terry preference pairs teach the reward head to prefer the fluent violation.

### Intended Use & Limitations
- Scores are **relative within the same prompt** (`r(x, y_1) > r(x, y_2)`) rather than calibrated probabilities across unrelated prompts.
- Text-only checkpoint: multimodal inputs (`image`, `audio`, `video`) are not supported after stripping the vision tower.

### Next: Targeted Bradley-Terry LoRA Continuation Pass
Our upcoming continuation LoRA pass targets **Precise IF** specifically without regressing Factuality or Safety:
1. **Verifiable constraint-violation pairs:** Augment the HelpSteer2/Skywork mixture with programmatically checked `IFEval`-style preference pairs where `chosen` passes deterministic regex/count/structure validators and `rejected` is a fluent LLM output violating one or more explicit constraints.
2. **Length-normalized / margin-calibrated Bradley-Terry loss:** Penalize unrequested verbosity on constrained prompts so constraint adherence dominates raw length.
3. **Full hybrid projection coverage:** Tune LoRA across both `linear_attn` (`in_proj_qkv`, `in_proj_z`, `out_proj`) and `self_attn` (`q_proj`, `k_proj`, `v_proj`, `o_proj`) + MLP (`gate_proj`, `up_proj`, `down_proj`) layers alongside the `score` head, gated strictly against RewardBench 2 overall and section floors before release.

---

## Citation

```bibtex
@misc{kreflux2026reward9b,
  title  = {Kreflux-Reward-9B: Single-Forward-Pass Scalar Reward Model on Qwen3.5},
  author = {Kreflux AI},
  year   = {2026},
  doi    = {10.57967/hf/12448},
  url    = {https://huggingface.co/Kreflux-AI/Kreflux-Reward-9B}
}
```

## License & Attribution

Released under the **Apache 2.0** license, derived from [`Qwen/Qwen3.5-9B`](https://huggingface.co/Qwen/Qwen3.5-9B). Preference training attribution: [`nvidia/HelpSteer2`](https://huggingface.co/datasets/nvidia/HelpSteer2) (CC-BY-4.0) and [`Skywork/Skywork-Reward-Preference-80K-v0.2`](https://huggingface.co/datasets/Skywork/Skywork-Reward-Preference-80K-v0.2).
