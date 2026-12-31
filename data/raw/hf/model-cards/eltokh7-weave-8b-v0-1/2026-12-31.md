---
license: cc-by-nc-4.0
language:
  - en
base_model: Qwen/Qwen3-Embedding-8B
tags:
  - relational-model
  - system-1
  - set-to-graph
  - entity-resolution
  - record-linkage
  - stance-detection
  - ranking
  - research-preview
---

<p align="center">
  <img src="docs/assets/weave-cover.png" alt="Weave Large Relational Model" width="280" />
</p>

# Weave-8B (Research Preview v0.1)

Weave-8B is an open-weights 8B relational model built on `Qwen/Qwen3-Embedding-8B` (text-only, licensed under `CC-BY-NC-4.0`).

It ships as standalone merged BF16 weights (`~14.2 GiB`, no PEFT required at inference). Give it a set of texts (up to ~200 short items or ~7 long documents) and a plain-English rule, or just a few labeled example pairs. In a single forward pass, with no output tokens generated, it returns the full `N × N` matrix of calibrated relationships across the entire set.

It runs locally on one NVIDIA GPU (24 GB+ VRAM) or an Apple Silicon Mac (32 GB+ unified memory), so private or restricted data never leaves your machine.

## Why a relational model

Most non-generative models read one text at a time (embeddings and classifiers), one pair at a time (`1 × 1` cross-encoders), or one query against a list (`1 × K` rerankers and decision models). If you want the full web of relationships across 200 items, you have to split the job into 19,900 pairwise calls or ~1,000 grouped calls. Every call sees only a small slice of the data, costs add up quickly, and answers often contradict each other if you swap `(A, B)` or shuffle the candidate list.

Weave works at `N × N`. Every item in the set attends to every other item in the same forward pass, and the model reads out the full relationship matrix at once.

That single change solves two problems at the same time. First, cost and latency stay flat as the graph gets dense: scoring all 19,900 pairs in a 200-item set takes about 2.2 seconds on one GPU (under half a cent) instead of thousands of API calls. Second, the answers stay coherent across the whole set. Swapping `(A, B)` flips Weave's answer 0.6% of the time on ordering and 0.3% on stance, compared to 7.2% to 66.6% for current decision models. One-to-one matches do not collide, rankings satisfy `P(A > B) + P(B > A) = 1`, and ordering calls return a `curl_ratio` that flags when a rubric cannot be flattened onto one scale.

You can swap the plain-English rule on the same set of texts to get a completely different graph, or skip writing a rule and pass a few example pairs instead.

## Benchmarks

<p align="center">
  <img src="docs/assets/eval-table.png" alt="Weave-8B v0.1 vs. System 1 Decision Models" width="760" />
</p>

<p align="center">
  <img src="docs/assets/score-vs-cost.png" alt="Weave-8B v0.1 Score vs. Cost" width="680" />
</p>

<p align="center">
  <img src="docs/assets/cost-scaling.png" alt="Weave-8B v0.1 Cost Scaling" width="680" />
</p>

## Five verbs

| Verb | Question | Output | Common uses |
|---|---|---|---|
| **`same`** | Are these two items the same thing, or in the same group? | Symmetric `N × N` probabilities, clusters, `.review` queue | Company and product deduplication, grouping records under a custom rule |
| **`link`** | Which row on the left matches which row on the right? | `1:1`, `n:1`, and `n:m` matching with an explicit "no match" option | Firm/patent crosswalks, schema matching, semantic diffs between two policy drafts |
| **`order`** | Which item ranks higher under this rule? | Skew-symmetric `N × N` probabilities, global ranking, `curl_ratio` | Ranking FOMC speeches by hawkishness, ordering timelines, sorting from examples |
| **`edge`** | Does A directly cause, entail, reply to, or depend on B? | Directed graph (`A → B`) | Causal and dependency graphs, clause edit trees, taxonomies |
| **`stance`** | Do two items agree, disagree, or talk past each other? | 3-way signed graph (`support` / `oppose` / `neither`), `.camps`, `.bridges` | Mapping opposing camps in public comments or debates without a fixed claim list |

One checkpoint includes two inference modes: `mode="fast"` (default, 1 pass) and `mode="deep"` (2 passes, feeding the predicted graph back into the upper layers for a second read on harder multi-hop or dense problems, still with zero output tokens).

## Quickstart

```bash
uv add "git+https://github.com/keltokhy/weave.git"
```

```python
from weave import Weave

# Auto-selects CUDA, Apple Silicon (MPS), or CPU
w = Weave.from_pretrained("eltokh7/weave-8b-v0.1")

# 1. Deduplicate or cluster records
groups = w.same(records, "Same real-world corporate entity")

# 2. 1:1 matching with explicit unmatched items
matches = w.link(left_cols, right_cols, "Same database attribute", cardinality="1:1")

# 3. Order-invariant ranking + Hodge scale consistency check
ranked = w.order(fomc_statements, "More hawkish about inflation")
print(ranked.ranking, ranked.curl_ratio)

# 4. Directed causal / dependency graph (Deep 2-pass mode)
dag = w.edge(clauses, "Clause A directly modifies or depends on Clause B", mode="deep")

# 5. Signed stance graph (no predefined claim list)
graph = w.stance(comments, "Comment A supports or opposes Comment B")
print(graph.camps, graph.bridges)
```

Code, CLI, and examples: [github.com/keltokhy/weave](https://github.com/keltokhy/weave)

## Scope and limitations

- **Text-only:** `Weave-8B 0.1` does not take image, audio, or video inputs.
- **Single-pass relational scope:** Built for fast relational judgment, matching, clustering, ranking, and stance graphs, not multi-step math, code execution, or open-ended text generation.
- **Context budget:** Defaults to `32,768`-token rooms on `>=64 GB` CUDA GPUs (`16,000` tokens on smaller GPUs and Apple Silicon), fitting up to ~`200` ~110-word records or ~`7` long (`2,000`-token) documents per room. Larger sets are tiled automatically.
- **Subtle stance polarity:** Telling issue similarity apart from within-issue disagreement on short, implicit, or sarcastic social posts is still hard for single-pass models. Check calibrated probabilities and `.review` queues on high-stakes calls.

## License

- **Model weights and inference code (`eltokh7/weave-8b-v0.1`, `github.com/keltokhy/weave`):** [Creative Commons Attribution-NonCommercial 4.0 International (CC-BY-NC-4.0)](https://creativecommons.org/licenses/by-nc/4.0/), free for academic, personal, and non-commercial research and evaluation. Commercial use, hosted commercial serving, or commercial distillation requires a separate license.
- **Base model:** Built on `Qwen/Qwen3-Embedding-8B` (Apache 2.0, modified with merged relational weights and custom relational heads).
