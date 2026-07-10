# DGX Spark 从入门到精通
# From Beginner to Expert: Mastering NVIDIA DGX Spark (GB10)

> 🌐 语言 / Language：**中文** · [English](docs/en/00-overview/README.md)

面向初级用户（特别是 Linux 不熟悉的新手）的 NVIDIA DGX Spark（GB10 Blackwell）中文教程。在 [NVIDIA 官方 playbook](https://github.com/NVIDIA/dgx-spark-playbooks) 和 [DGX Spark 玩家社区](https://dgx-spark.ai) 与 [官方文档](https://docs.nvidia.com/dgx/dgx-spark/index.html) 基础上，补充更细节的操作说明、预期输出与常见坑，让你从开箱到跑通实战项目。

> 中文用户请进入 👉 [`docs/zh/`](docs/zh/00-overview/README.md) · English readers 👉 [`docs/en/`](docs/en/00-overview/README.md)

---

## 学习路径 / Learning Path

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
| [40 实战项目](docs/zh/40-hands-on-projects/README.md) | 入门必修：精读官方 playbook（Ollama、Open WebUI、vLLM…） | ⭐～⭐⭐ |
| [50 进阶案例](docs/zh/50-advanced-cases/README.md) | 多技术组合的端到端项目，按兴趣挑 | ⭐⭐⭐ |
| [90 常见问题](docs/zh/90-faq/README.md) | 按主题分类的 FAQ 知识库，随时查阅 | — |

---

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
