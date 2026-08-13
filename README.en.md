# From Beginner to Expert: Mastering NVIDIA DGX Spark (GB10)

# DGX Spark 从入门到精通

> Put a desktop-sized **1 PFLOP** personal AI supercomputer to real use.

![Docs License](https://img.shields.io/badge/docs-CC_BY--SA_4.0-blue)
![Code License](https://img.shields.io/badge/code-Apache--2.0-green)
![Bilingual](https://img.shields.io/badge/中文-English-informational)
![Hardware](https://img.shields.io/badge/hardware-DGX_Spark_GB10-76b900)

> 🌐 Language：**English** · [中文](README.md)
> English readers 👉 [`docs/en/`](docs/en/00-overview/README.md)　·　中文读者 👉 [`docs/zh/`](docs/zh/00-overview/README.md)

---

## What This Is

[**DGX Spark**](https://docs.nvidia.com/dgx/dgx-spark/index.html) is NVIDIA's desktop-class personal AI supercomputer — a single **GB10 Grace Blackwell Superchip** that fuses a Grace CPU and a Blackwell GPU into one chip, packed into a small box that fits on your desk. It can run inference and fine-tuning of multi-billion-parameter large models, making it a serious piece of hardware for individuals and small teams exploring generative AI.

But once you have it in hand? The [official playbook](https://github.com/NVIDIA/dgx-spark-playbooks) is concise and efficient; for newcomers not yet comfortable with Linux, many steps feel like a "black box" — the commands run, but you don't know why, and when something errors out you have no idea where to look.

**This tutorial is written for those users**: building on the official content, it breaks every step down — what to do, why, what success looks like, and how to fix it when it breaks. A close English reading with beginner-friendly detail — complementary, never a copy.

## DGX Spark Specs at a Glance

> Full specs in [00 Overview](docs/en/00-overview/README.md); refer to official sources for exact values.

| | |
|---|---|
| **Architecture** | GB10 Grace Blackwell Superchip (Grace CPU + Blackwell GPU) |
| **AI Compute** | up to **1 PFLOP** FP4 |
| **Unified Memory** | **128 GB** LPDDR5x, shared by CPU/GPU, 273 GB/s bandwidth |
| **High-speed Network** | ConnectX‑7 NIC @ **200 Gbps** — multi-node clustering ready |
| **Power** | 240 W (GPU TDP 140 W), desktop-class plug-and-play |
| **OS** | DGX OS 7 (based on Ubuntu 24.04) |

### What This Desktop Device Can Run

Don't let "desktop-class" fool you — with 200 Gbps interconnect linking multiple Sparks into a cluster, it can run today's top open-source LLMs and multimodal generative models. All of the following are community-verified practices:

| Model | Topology | Capability | Reference |
|---|---|---|---|
| **DeepSeek-V4-Flash** | 2× DGX Spark (TP=2) | vLLM + speculative decoding, FP8, up to 1M context | [vLLM recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Flash)、[NVIDIA forum guide](https://forums.developer.nvidia.com/t/guide-deepseek-v4-flash-on-2x-dgx-spark-gb10-reproducible-vllm-serving-recipe-up-to-1m-token-context/374742) |
| **GLM-5.2** | 4× DGX Spark | NVFP4 / mixed quantization, up to 655K context | [tonyd2wild recipe](https://github.com/tonyd2wild/GLM-5.2-QuantTrio-200K-4x-DGX-Spark--36tok-s)、[XanuNetworks full version](https://github.com/XanuNetworks/GLM-5.2-QuantTrio-DCP-4x-DGX-Spark) |
| **MiniMax-H3** | single DGX Spark | text-to-video / image-to-video+audio, ComfyUI + NVFP4 | [HuggingFace NVFP4](https://huggingface.co/dotexec/MiniMax-H3-T2V-NVFP4)、[npaka tutorial](https://note.com/npaka/n/n0cbbbc57b488?hl=en) |

> [Advanced case 56](docs/en/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md) in this tutorial walks you through reproducing the "dual-spark DeepSeek" setup above.

## What Makes This Tutorial Different

It's not official documentation that's in short supply — it's the "**beginner-friendly**" layer on top. Every hands-on chapter follows the same pattern:

- 🧭 **Every command explains "what + why"** — the context the official docs often skip, filled in here
- ✅ **Every step shows "expected output"** — so you can tell at a glance whether it worked
- ⚠️ **Every step flags "common pitfall + quick fix"** — no panic on errors; links straight to the relevant [FAQ](docs/en/90-faq/README.md) category
- 📍 **Every command is marked with where it runs** — `# On DGX Spark` vs `# On your laptop`, no more confusion

If you have zero Linux background, don't worry — concepts are introduced exactly where they're used.

## Learning Path

```
00 Overview ──► 10 Power-on ──► 20 Software ──► 30 Environment
                                          │
                                          ▼
              50 Advanced  ◄── 40 Hands-on (required basics)
              (pick by interest)    (learn in order)
                                  │
                                  ▼
                             90 FAQ
                          (browse anytime)
```

| Section | Contents | Level |
|---|---|---|
| [00 Overview](docs/en/00-overview/README.md) | Intro, what DGX Spark is, how to use this tutorial | — |
| [10 Power-on Setup](docs/en/10-power-on-setup/README.md) | Unboxing, power-on, first login, NVIDIA Sync | ⭐ |
| [20 Software Install](docs/en/20-software-install/README.md) | System update, drivers, CUDA, container runtime | ⭐ |
| [30 Environment Config](docs/en/30-environment-config/README.md) | Python/conda, Docker NGC, VS Code, SSH | ⭐⭐ |
| [40 Hands-on Projects](docs/en/40-hands-on-projects/README.md) | Required basics: close reading of the official playbook (Ollama, Open WebUI…) | ⭐～⭐⭐ |
| [50 Advanced Cases](docs/en/50-advanced-cases/README.md) | End-to-end projects combining multiple technologies, pick by interest | ⭐⭐⭐ |
| [90 FAQ](docs/en/90-faq/README.md) | Topic-categorized FAQ knowledge base, browse anytime | — |

## Featured Build: Dual-Spark DeepSeek-V4-Flash-0731

> ⭐⭐⭐ Advanced · 90–150 min · [Open case](docs/en/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md)

Connect **two DGX Sparks** via fabric into a TP=2 cluster and deploy DeepSeek-V4-Flash-0731 with vLLM + DSpark speculative decoding + a 1M-context NVFP4 KV cache. This is the tutorial's flagship deep-dive — from image build and multi-node networking to distributed inference tuning, fully reproducible end to end.

## Table of Contents

> All sections below. Chinese is the canonical source (`docs/zh/`); this English mirror (`docs/en/`) keeps paths one-to-one.

**📘 Foundation Track (learn in order)**
- [00 Overview](docs/en/00-overview/README.md) — what DGX Spark is, specs at a glance, how to use this tutorial
- [10 Power-on Setup](docs/en/10-power-on-setup/README.md) — unboxing, power-on, first login, NVIDIA Sync ⭐
- [20 Software Install](docs/en/20-software-install/README.md) — system update, drivers, CUDA, container runtime ⭐
- [30 Environment Config](docs/en/30-environment-config/README.md) — Python/conda, Docker NGC, VS Code, SSH ⭐⭐

**🛠️ Hands-on Projects (required basics)**
- [41 Ollama Inference](docs/en/40-hands-on-projects/41-ollama-inference/README.md) — run your first LLM after setup ⭐
- [42 Open WebUI](docs/en/40-hands-on-projects/42-open-webui/README.md) — put a browser chat UI in front of Ollama ⭐⭐

**🚀 Advanced Cases (pick by interest)**
- [56 Dual-Spark DeepSeek-V4-Flash-0731](docs/en/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md) — 2× Spark as a TP=2 cluster ⭐⭐⭐

**🔍 FAQ (browse anytime)**
- [91 Hardware/Power](docs/en/90-faq/91-hardware-power.md) · [92 System/Linux](docs/en/90-faq/92-system-os.md) · [93 Software & Drivers](docs/en/90-faq/93-software-driver.md) · [94 Environment](docs/en/90-faq/94-environment.md) · [95 Inference](docs/en/90-faq/95-inference.md) · [96 Training/Fine-tune](docs/en/90-faq/96-training-finetune.md) · [97 Network/Multi-node](docs/en/90-faq/97-network-multinode.md) · [98 Performance](docs/en/90-faq/98-performance.md)

> More cases (MiniMax-H3, vLLM, fine-tuning…) are in progress. Open an issue on GitHub to tell us what you'd like to see.

## Relationship to Official Content

This tutorial **does not copy** NVIDIA's official English content. It is a close reading with beginner-friendly detail (per-command explanation, expected output, common pitfalls). Each case links to the official English source at the top — complementary, never duplicated.

## Sources & Acknowledgements

- [NVIDIA DGX Spark Playbooks](https://github.com/NVIDIA/dgx-spark-playbooks)
- [DGX Spark Community](https://dgx-spark.ai)
- [NVIDIA DGX Spark Official Docs](https://docs.nvidia.com/dgx/dgx-spark/index.html)
- [NVIDIA DGX Spark Developer Forum](https://forums.developer.nvidia.com/c/accelerated-computing/dgx-spark-gb10)

## Contributing

Issues and PRs are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

This repo is dual-licensed (see [NOTICE](NOTICE)):
- **Tutorial docs** (`.md` under `docs/`): [CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0)
- **Code scripts**: [Apache-2.0](LICENSE)
