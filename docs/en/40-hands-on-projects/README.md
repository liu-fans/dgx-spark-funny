**English** | [中文](../../zh/40-hands-on-projects/README.md)
> Translation status: ✅ synced with zh

# 40 Hands-on Projects (Core, Required)

This section is the "core required" track — typical cases handpicked from NVIDIA's ~40 official playbooks, presented as a **close reading + beginner-friendly detail** (an explanation for every command, expected output, and common pitfalls). The skills build on one another, so it's best learned **in order**. We do not copy the official English content; each case begins with a link to the official source, complementary rather than duplicated.

## Case Index

| No. | Case | Skills covered | Difficulty | Est. time | Status |
|---|---|---|---|---|---|
| [41](41-ollama-inference/README.md) | First LLM inference (Ollama) | Run a model from the command line | ⭐ | 20 min | ✅ |
| [42](42-open-webui/README.md) | WebUI chat interface (Open WebUI) | Containers + web services | ⭐⭐ | 30 min | ✅ |
| 43 | High-performance inference with vLLM | Production-grade inference framework | ⭐⭐ | 40 min | 🚧 TODO |
| 44 | Image generation with ComfyUI | Multimodal / diffusion models | ⭐⭐ | 40 min | 🚧 TODO |
| 45 | Fine-tuning a small model | Training / fine-tuning intro | ⭐⭐ | 60 min | 🚧 TODO |
| 46 | Remote development with VS Code | Development workflow | ⭐ | 20 min | 🚧 TODO |
| 47 | Multi-Spark networking (optional) | Multi-node / networking | ⭐⭐ | 30 min | 🚧 TODO |

## Suggested Learning Order

41 → 42 → 43 → 46 → 44 → 45 → 47

Inference before training, single-node before multi-node. Each case takes about 20–60 minutes; finish one before moving to the next.

## Relationship to the Official Content

All cases in this section are based on the [NVIDIA DGX Spark Playbooks](https://github.com/NVIDIA/dgx-spark-playbooks) — a close reading with beginner-friendly additions, not a copy of the official English text. Each case marks its `🌐 Official English source` link at the top.
