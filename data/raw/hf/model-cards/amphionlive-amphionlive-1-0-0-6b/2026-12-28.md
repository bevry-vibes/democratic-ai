---
base_model: Qwen/Qwen3-0.6B
license: apache-2.0
pipeline_tag: audio-to-audio
tags:
- amphionlive
- audio
- full-duplex
base_model_relation: finetune
---

# AmphionLive-1.0-0.6B

[![Paper](https://img.shields.io/badge/arXiv-2612.13684-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.13684) [![Full Stereo Edition](https://img.shields.io/badge/Full%20Stereo-EmiliaDuplex-0F766E?logo=huggingface&logoColor=white)](https://huggingface.co/datasets/AmphionLive/EmiliaDuplex) [![EmiliaDuplex-Compact](https://img.shields.io/badge/Compact%20Edition-EmiliaDuplex--Compact-0F766E?logo=huggingface&logoColor=white)](https://huggingface.co/datasets/AmphionLive/EmiliaDuplex-Compact)  
[![EmiliaDuplex Demo Page](https://img.shields.io/badge/Demo%20Page-EmiliaDuplex-0969da?logo=githubpages&logoColor=white)](https://emiliaduplex.github.io/) [![AmphionLive GitHub](https://img.shields.io/badge/GitHub-AmphionLive-24292f?logo=github&logoColor=white)](https://github.com/AmphionTeam/AmphionLive) [![Experience Live](https://img.shields.io/badge/Experience%20Live-amphionlive.github.io-6D28D9)](https://amphionlive.github.io/)

AmphionLive-1.0 is a multilingual full-duplex speech interaction model. It processes incoming audio in 80 ms frames while it speaks, so users can interrupt mid-reply. With the AmphionLive harness, it can answer voice questions, call tools and delegate longer tasks to a backend agent.

This release is the smallest checkpoint in the family, intended for scaling studies and ablations. It bundles a BF16 Thinker with the LoRA adapter merged into [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B), plus the tokenizer, chat template, audio projector and duplex heads.

[Source and documentation](https://github.com/AmphionTeam/AmphionLive) · [Project page](https://amphionlive.github.io/) · [EmiliaDuplex dataset](https://huggingface.co/datasets/AmphionLive/EmiliaDuplex) · [All checkpoints](https://huggingface.co/AmphionLive)

## AmphionLive demo

<video src="https://github.com/user-attachments/assets/015eff0a-51cc-449b-afa2-a86dda7dd1e7?raw=1" controls playsinline preload="metadata" width="100%"></video>

[Open the demo video](https://github.com/user-attachments/assets/015eff0a-51cc-449b-afa2-a86dda7dd1e7?raw=1)

## Run on an NVIDIA GPU

Set up and activate the CUDA environment, then run the following from the source checkout's `model_serving/` directory. [GPU setup guide](https://github.com/AmphionTeam/AmphionLive/blob/main/model_serving/README.md#quick-start)

```bash
hf download AmphionLive/AmphionLive-1.0-0.6B --local-dir ./weights/amphionlive-0.6b
hf download nvidia/nemotron-3.5-asr-streaming-0.6b nemotron-3.5-asr-streaming-0.6b.nemo \
  --local-dir ./weights/nemotron-3.5-asr-streaming-0.6b
hf download AmphionLive/AmphionLive-1.0-Talker --local-dir ./weights/amphionlive-1.0-talker
```

Set these fields in `config/model.yaml`.

```yaml
encoder_path: weights/nemotron-3.5-asr-streaming-0.6b/nemotron-3.5-asr-streaming-0.6b.nemo
dots_path: weights/amphionlive-1.0-talker
talker_bridge: false
```

Start the server with the downloaded checkpoint.

```bash
python -m amphionlive1.batched_server \
  --checkpoint ./weights/amphionlive-0.6b --config config/model.yaml
```

Connect from the browser for voice Q&A or configure the harness for coding-agent delegation. [Browser client](https://github.com/AmphionTeam/AmphionLive/blob/main/docs/get-started/hosts/web.md) · [Supported hosts](https://github.com/AmphionTeam/AmphionLive#get-started)

The published 0.6B checkpoint has no verified full-server memory measurement yet.

## Provenance

The model is derived from [Qwen/Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B). The included chat template follows [Xiaomi MiMo](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B).

## License

AmphionLive’s contributions to these weights are released under the [Apache License 2.0](LICENSE). The [Qwen3-0.6B backbone](LICENSE-BASE-QWEN.txt) uses Apache 2.0. The Xiaomi MiMo chat template retains its [MIT terms](LICENSE-MIMO.txt).

## Model family

[1.7B](https://huggingface.co/AmphionLive/AmphionLive-1.0-1.7B) · [4B](https://huggingface.co/AmphionLive/AmphionLive-1.0-4B) · [9B](https://huggingface.co/AmphionLive/AmphionLive-1.0-9B) · [Shared Talker](https://huggingface.co/AmphionLive/AmphionLive-1.0-Talker)

## Citation

If you use AmphionLive in your research, please cite [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://huggingface.co/papers/2612.13684).

```bibtex
@misc{li2026amphionliveopensourcefullduplexvoice,
      title={AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent},
      author={Jiaqi Li and Yutong Bian and Yanglin Zhang and Zihao Wang and Wancheng Niu and Luoyuan Zhang and Junjie Ma and Yingda Shen and Yuxiang Wang and Zhizheng Wu},
      year={2026},
      eprint={2612.13684},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2612.13684},
}
```