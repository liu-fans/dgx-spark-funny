# DGX Spark 从入门到精通

# From Beginner to Expert: Mastering NVIDIA DGX Spark (GB10)

> 把一台桌面大小的 **1 PFLOP** 个人 AI 超算，真正用起来。

![Docs License](https://img.shields.io/badge/docs-CC_BY--SA_4.0-blue)
![Code License](https://img.shields.io/badge/code-Apache--2.0-green)
![Bilingual](https://img.shields.io/badge/中文-English-informational)
![Hardware](https://img.shields.io/badge/hardware-DGX_Spark_GB10-76b900)

> 🌐 语言 / Language：**中文** · [English](docs/en/00-overview/README.md)
> 中文读者 👉 [`docs/zh/`](docs/zh/00-overview/README.md)　·　English readers 👉 [`docs/en/`](docs/en/00-overview/README.md)

---

## 这是什么

[**DGX Spark**](https://docs.nvidia.com/dgx/dgx-spark/index.html) 是 NVIDIA 的桌面级个人 AI 超级计算机——一块 **GB10 Grace Blackwell Superchip**，把 Grace CPU 与 Blackwell GPU 融合进一颗芯片，塞进一台能放在桌上的小盒子。它跑得动百亿参数级大模型的推理与微调，是个人与小团队探索生成式 AI 的硬件利器。

但拿到手之后呢？[官方 playbook](https://github.com/NVIDIA/dgx-spark-playbooks) 写得精炼高效，对 Linux 不熟的新手来说，很多步骤像「黑盒」——命令能跑通，却不知道为什么；一旦报错，更不知道从何查起。

**这本教程就是为这些用户写的**：在官方内容基础上，把每一步拆开讲清楚——做什么、为什么、成功长什么样、报错了怎么修。中文精读，互补不复制。

## DGX Spark 规格速览

> 完整规格见 [00 总览](docs/zh/00-overview/README.md)，具体数值以官方为准。

| | |
|---|---|
| **架构** | GB10 Grace Blackwell Superchip（Grace CPU + Blackwell GPU） |
| **AI 算力** | 高达 **1 PFLOP** FP4 |
| **统一内存** | **128 GB** LPDDR5x，CPU/GPU 共享，273 GB/s 带宽 |
| **高速网络** | ConnectX‑7 网卡 @ **200 Gbps**——可多机互联组集群 |
| **功耗** | 240 W（GPU TDP 140 W），桌面级即插即用 |
| **系统** | DGX OS 7（基于 Ubuntu 24.04） |

### 这台桌面设备能跑什么

别被「桌面级」骗了——凭借 200 Gbps 互联把多台 Spark 组成集群，它能跑动当今顶级开源大模型与多模态生成模型。以下均为社区已验证实践：

| 模型 | 部署形态 | 能力 | 参考 |
|---|---|---|---|
| **DeepSeek-V4-Flash** | 2× DGX Spark（TP=2） | vLLM + 投机解码，FP8，最高 1M 上下文 | [vLLM recipe](https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Flash)、[NVIDIA 论坛指南](https://forums.developer.nvidia.com/t/guide-deepseek-v4-flash-on-2x-dgx-spark-gb10-reproducible-vllm-serving-recipe-up-to-1m-token-context/374742) |
| **GLM-5.2** | 4× DGX Spark | NVFP4 / 混合量化，最高 655K 上下文 | [tonyd2wild recipe](https://github.com/tonyd2wild/GLM-5.2-QuantTrio-200K-4x-DGX-Spark--36tok-s)、[XanuNetworks 全量版](https://github.com/XanuNetworks/GLM-5.2-QuantTrio-DCP-4x-DGX-Spark) |
| **MiniMax-H3** | 单机 DGX Spark | 文生视频 / 图生视频+音频，ComfyUI + NVFP4 | [HuggingFace NVFP4](https://huggingface.co/dotexec/MiniMax-H3-T2V-NVFP4)、[npaka 教程](https://note.com/npaka/n/n0cbbbc57b488?hl=en) |

> 本教程的[进阶案例 56](docs/zh/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md) 就是手把手带你复现其中的「双机 DeepSeek」。

## 这个教程有什么不同

市面上不缺官方文档，缺的是「**对新手友好**」的那一层。每个实操章节都遵循统一写法：

- 🧭 **每条命令都解释「做什么 + 为什么」**——官方常省略的背景，这里补上
- ✅ **每步都有「预期输出」**——让你一眼看出是否成功
- ⚠️ **每步都标「常见坑 + 快速修复」**——遇到报错不慌，链到 [FAQ](docs/zh/90-faq/README.md) 对应分类
- 📍 **标注每条命令在哪台机器跑**——`# 在 DGX Spark 上` 还是 `# 在你的笔记本上`，不再迷糊

如果你完全没有 Linux 基础，也不必担心——用到哪里就讲到哪里。

## 学习路径

```
00 总览 ──► 10 上电配置 ──► 20 软件安装 ──► 30 环境配置
                                              │
                                              ▼
              50 进阶案例  ◄── 40 实战项目（入门必修）
              （按兴趣挑）           （顺序学）
                                       │
                                       ▼
                                  90 常见问题
                                   （随时查阅）
```

| 章节 | 内容 | 难度 |
|---|---|---|
| [00 总览](docs/zh/00-overview/README.md) | 项目介绍、DGX Spark 是什么、如何使用本教程 | — |
| [10 上电配置](docs/zh/10-power-on-setup/README.md) | 开箱、上电、首次登录、NVIDIA Sync | ⭐ |
| [20 软件安装](docs/zh/20-software-install/README.md) | 系统更新、驱动、CUDA、容器运行时 | ⭐ |
| [30 环境配置](docs/zh/30-environment-config/README.md) | Python/conda、Docker NGC、VS Code、SSH | ⭐⭐ |
| [40 实战项目](docs/zh/40-hands-on-projects/README.md) | 入门必修：精读官方 playbook（Ollama、Open WebUI…） | ⭐～⭐⭐ |
| [50 进阶案例](docs/zh/50-advanced-cases/README.md) | 多技术组合的端到端项目，按兴趣挑 | ⭐⭐⭐ |
| [90 常见问题](docs/zh/90-faq/README.md) | 按主题分类的 FAQ 知识库，随时查阅 | — |

## 招牌实战：双机部署 DeepSeek-V4-Flash-0731

> ⭐⭐⭐ 高级 · 90–150 分钟 · [进入案例](docs/zh/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md)

把**两台 DGX Spark** 用 fabric 互联组成 TP=2 集群，用 vLLM + DSpark 投机解码 + 1M 上下文 NVFP4 KV 缓存，部署 DeepSeek-V4-Flash-0731。这是整本教程的深度招牌——从镜像构建、多机网络、到分布式推理调优，全流程可复现。

## 内容目录

> 全部章节如下，中文为权威源（`docs/zh/`），英文镜像路径一一对应（`docs/en/`）。

**📘 基础路线（按顺序学）**
- [00 总览](docs/zh/00-overview/README.md) — DGX Spark 是什么、规格速览、如何使用本教程
- [10 上电配置](docs/zh/10-power-on-setup/README.md) — 开箱、上电、首次登录、NVIDIA Sync ⭐
- [20 软件安装](docs/zh/20-software-install/README.md) — 系统更新、驱动、CUDA、容器运行时 ⭐
- [30 环境配置](docs/zh/30-environment-config/README.md) — Python/conda、Docker NGC、VS Code、SSH ⭐⭐

**🛠️ 实战项目（入门必修）**
- [41 Ollama 推理](docs/zh/40-hands-on-projects/41-ollama-inference/README.md) — 装好机后跑通第一个大模型 ⭐
- [42 Open WebUI](docs/zh/40-hands-on-projects/42-open-webui/README.md) — 给 Ollama 套上浏览器聊天界面 ⭐⭐

**🚀 进阶案例（按兴趣挑）**
- [56 双机部署 DeepSeek-V4-Flash-0731](docs/zh/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md) — 2× Spark 组 TP=2 集群 ⭐⭐⭐

**🔍 常见问题（随时查阅）**
- [91 硬件/上电](docs/zh/90-faq/91-hardware-power.md) · [92 系统/Linux](docs/zh/90-faq/92-system-os.md) · [93 软件驱动](docs/zh/90-faq/93-software-driver.md) · [94 环境](docs/zh/90-faq/94-environment.md) · [95 推理](docs/zh/90-faq/95-inference.md) · [96 训练微调](docs/zh/90-faq/96-training-finetune.md) · [97 网络/多机](docs/zh/90-faq/97-network-multinode.md) · [98 性能](docs/zh/90-faq/98-performance.md)

> 更多案例（MiniMax-H3、vLLM、微调…）持续更新中，欢迎在 GitHub 提 issue 告诉我们你想看什么。

## 与官方内容的关系

本教程**不复制** NVIDIA 官方英文内容，而是中文精读 + 新手细节补充（每条命令的解释、预期输出、常见坑）。每个案例开头标注「🌐官方英文原文」链接，做互补不重复。

## 信息来源与致谢

- [NVIDIA DGX Spark Playbooks](https://github.com/NVIDIA/dgx-spark-playbooks)
- [DGX Spark 玩家社区](https://dgx-spark.ai)
- [NVIDIA DGX Spark 官方文档](https://docs.nvidia.com/dgx/dgx-spark/index.html)
- [NVIDIA DGX Spark 开发者论坛](https://forums.developer.nvidia.com/c/accelerated-computing/dgx-spark-gb10)

## 贡献

欢迎提交 issue 和 PR，请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 协议 / License

本仓库采用双协议（详见 [NOTICE](NOTICE)）：
- **教程文档**（`docs/` 下 `.md`）：[CC BY-SA 4.0](LICENSE-CC-BY-SA-4.0)
- **代码脚本**：[Apache-2.0](LICENSE)
