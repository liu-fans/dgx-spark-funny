**English** | [中文](../../zh/00-overview/README.md)
> Translation status: ✅ synced with zh

# 00 Overview

## What This Tutorial Is

This is an English (mirrored) tutorial for **beginners** — especially newcomers not yet comfortable with the Linux command line — covering the NVIDIA DGX Spark (GB10 Blackwell). Building on NVIDIA's [official playbooks](https://github.com/NVIDIA/dgx-spark-playbooks) and [official documentation](https://docs.nvidia.com/dgx/dgx-spark/index.html), we add more detailed operating instructions: an explanation for every command, expected output, and common pitfalls, walking you from unboxing all the way to running real projects.

This tutorial **does not copy** the official English content. It is a close reading with beginner-friendly detail — complementary, never duplicated.

> ℹ️ `docs/zh/` is the canonical source (written first, in Chinese). This English mirror (`docs/en/`) keeps paths one-to-one with the Chinese version.

## Who It's For

- New users who just received a DGX Spark and want to get productive quickly
- Beginners unfamiliar with the Linux command line who want every command explained
- Developers who want to run their first AI task (inference / fine-tuning) on Spark
- Advanced users looking into multi-node networking and production deployment

If you have no Linux background at all, don't worry — wherever a command is used, this tutorial spells out "what it does and why," and marks whether each command runs on the Spark or on your laptop.

## What Is DGX Spark

DGX Spark is NVIDIA's personal AI supercomputer, built around the **GB10 Grace Blackwell Superchip** (a Grace CPU + Blackwell GPU superchip), designed for desktop AI development and prototyping. It can run inference and fine-tuning of multi-billion-parameter large models, making it a powerful tool for individuals and small teams exploring generative AI.

**Specs at a glance** (refer to official sources for exact values):

| **Spec** | **Details** |
|----------|--------------|
| **Architecture** | NVIDIA Grace Blackwell |
| **GPU** | Blackwell, sm_121 |
| **CPU** | 20-core Arm (10 × Cortex-X925 + 10 × Cortex-A725) |
| **CUDA Cores** | 6,144 Blackwell |
| **Tensor Cores** | 5th generation |
| **RT Cores** | 4th generation |
| **Tensor Performance** | up to **1 PFLOP** FP4 |
| **System Memory** | 128 GB LPDDR5x (unified memory) |
| **Memory Interface** | 256-bit |
| **Memory Bandwidth** | 273 GB/s |
| **Storage** | 1 TB ~ 4 TB NVMe M.2 (self-encrypting) |
| **USB** | 4 × USB Type-C |
| **Ethernet** | 1 × RJ-45 port, 10 GbE |
| **NIC** | ConnectX-7 NIC @ 200 Gbps |
| **Wi-Fi** | Wi-Fi 7 |
| **Bluetooth** | BT 5.4 |
| **Audio Output** | HDMI multi-channel audio output |
| **Power Supply** | 240 W |
| **GPU Power (TDP)** | 140 W (GB10) |
| **Display Output** | 1 × HDMI 2.1a, up to 3 × USB-C (DP Alt Mode) DisplayPort |
| **NVENC / NVDEC** | 1 each |
| **OS** | NVIDIA DGX™ OS7, based on Ubuntu 24.04 (Noble) |


## Prerequisites

Before you start, you need:
- A DGX Spark device
- A computer for remote operation (Windows / macOS / Linux all work)
- A network connection (internet access, for downloading models and software)
- Optional: a monitor and keyboard (for local operation; remote is usually more convenient)
- Optional: an Ethernet cable (direct connection or to a router)

## How to Use This Tutorial

### Reading Path

Follow the section numbers in order: **00 (Overview) → 10 (Power-on) → 20 (Software) → 30 (Environment) → 40 (Hands-on) → advanced topics in 50**. `90 FAQ` is a reference you can consult anytime, in any order.

### Reading Bilingually

Chinese is the canonical source (`docs/zh/`); English is a mirror (`docs/en/`). Each page has an `English | 中文` toggle link at the top. Commands, code, and proper nouns (Ollama, CUDA, Spark) stay in English.

### Symbol Conventions

- `# On the DGX Spark` / `# On your laptop` — marks where each command should run.
- `✅ Expected output` — what you'll see when a command succeeds.
- `⚠️ If it errors` — the most common errors for that step, with quick fixes.
- `⚠️ Note` — reminders for dangerous operations (sudo, deletion, network changes).
- `🌐 Official English source` — the corresponding NVIDIA documentation/playbook link.

## Learning Path Diagram

```
00 Overview ──► 10 Power-on ──► 20 Software Install ──► 30 Environment Config
                                              │
                                              ▼
              50 Advanced Cases  ◄── 40 Hands-on Projects (core, do these first)
              (pick by interest)            (learn in order)
                                       │
                                       ▼
                                  90 FAQ
                                   (consult anytime)
```


## Feedback & Contributing

Found a mistake or have a suggestion? Feel free to open an issue or PR on GitHub. See [CONTRIBUTING.md](../../../CONTRIBUTING.md) for how to contribute.
