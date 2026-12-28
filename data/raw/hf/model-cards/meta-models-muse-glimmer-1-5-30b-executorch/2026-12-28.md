---
license: apache-2.0
base_model: meta-models/Muse-Glimmer-1.5-30B
base_model_relation: quantized
pipeline_tag: image-text-to-text
tags:
  - executorch
  - muse-inference
---
# Muse Glimmer 1.5 30B — ExecuTorch checkpoints

**Model cards:** [Original model](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) · [INT4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4) · [NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) · [GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)

<!-- getting-started:start -->
> **Temporary getting started guide:** Until native Muse Glimmer 1.5 support lands in upstream engines, see the [Muse Glimmer 1.5 Getting Started guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md) to set up and run the model.
<!-- getting-started:end -->

[muse-inference](https://github.com/meta-models/muse-inference#readme) automatically selects and downloads the appropriate checkpoint for your hardware. See the package README for installation, serving, and client examples.

## Checkpoints

You can also download checkpoints directly based on your hardware and whether you need vision support.

| Hardware | Quantization | Input | Directory |
|---|---|---|---|
| Apple silicon | INT4 | Text + vision | `metal-int4-text-vision/` |
| Apple silicon | INT4 | Text only | `metal-int4-text/` |
| NVIDIA GPU | INT4 | Text + vision | `cuda-int4-text-vision/` |
| NVIDIA GPU | INT4 | Text only | `cuda-int4-text/` |
| NVIDIA Blackwell (RTX 5090) | NVFP4 | Text + vision | `cuda-nvfp4-text-vision/` |
| NVIDIA Blackwell (RTX 5090) | NVFP4 | Text only | `cuda-nvfp4-text/` |
| AMD GPU | INT4 | Text + vision or text only | `native-int4/` |

`native-int4/` also runs on Linux x86-64 CPUs with the same muse-inference ROCm wheel (no GPU needed).
