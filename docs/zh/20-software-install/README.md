[English](../../en/20-software-install/README.md) | **中文**
> 翻译状态：✅已同步 zh

# 20 基础软件安装

> 难度：⭐ 入门
> 预计时间：40 分钟
> 你将学会：系统更新、确认 NVIDIA 驱动、CUDA、NVIDIA Container Toolkit
> 前置条件：完成 [10 上电配置](../10-power-on-setup/README.md)
> 🌐官方英文原文：https://docs.nvidia.com/dgx/dgx-spark/system-overview.html#software

> 🚧 本章正在撰写中。

## 场景导入

Spark已预置基础的软件环境：
- **NVIDIA DGX OS**：针对 AI 工作负载优化的操作系统
- **开发工具**：CUDA、cuDNN 以及 NVIDIA 的完整开发生态系统
- **容器支持**：Docker 与 NVIDIA Container Runtime，便于快速部署
- **NGC 集成**：可直接访问 NVIDIA 的容器镜像仓库（NVIDIA GPU Cloud）

您还可根据需要自行安装以下软件：

- **uv**：由 Astral 开发的超快速 Python 包管理器与项目管理工具，用 Rust 编写，可作为 pip、pip-tools 和 virtualenv 的极速替代品。
- **nvm**（Node Version Manager）：Node.js 版本管理器，允许在同一台机器上轻松安装、切换和管理多个不同版本的 Node.js 环境。
- **hf**（Hugging Face CLI）：Hugging Face 官方命令行工具，用于在终端快速下载、上传以及管理 AI 模型、数据集和与 Hugging Face Hub 的交互。
- **Miniconda**：轻量级的 Anaconda 发行版，只包含 Conda 核心、Python 以及少数基础必需包，是构建隔离的 Python 科学计算与工程环境的标配工具。
- **tmux**：终端复用器（Terminal Multiplexer），允许在单个终端窗口中创建、访问和控制多个开发会话。即使本地笔记本断开 SSH 连接，服务器上的任务和脚本依然会在后台持续稳定运行。

## 分步操作

### 步骤 1：安装与使用 uv

* **安装方法**： `curl -LsSf https://astral.sh/uv/install.sh | sh`

* **验证方法**：`uv --version`
* **预期输出**：
```
uv x.y.z (built-in-date) # 例如 uv 0.6.0 (2025-02-15)
```

* **常用命令**：
  * 创建虚拟环境：`uv venv`
  * 极速安装依赖：`uv pip install -r requirements.txt`



### 步骤 2：安装与使用 nvm

* **安装方法** `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.5/install.sh | bash`

* **验证方法**： `nvm --version`
* **预期输出**：
```
0.xx.x    # 例如 0.40.1 

```


* **常用命令**：
* 安装并使用指定的 Node 版本：`nvm install 20 && nvm use 20`
* 查看已安装版本：`nvm ls`



### 步骤 3：安装与使用 hf (Hugging Face CLI)

* **安装方法**：`curl -LsSf https://hf.co/cli/install.sh | bash`
* **验证方法**：`hf --help`
* **预期输出**：终端会打印出工具的帮助文档，开头通常为：
```
Usage: hf [OPTIONS] COMMAND [ARGS]...

```

* **常用命令**：
* 登录账号（需提供 Token）：`hf auth login`
* 下载模型：`hf download 机构名/模型名`

### 步骤 4：安装与使用 Miniconda

* **安装方法**：
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh  # 注意：选择aarch64版本
bash Miniconda3-latest-XXX.sh

```

* **验证方法**：`conda --version`
* **预期输出**：
```
conda 24.x.x # 或者是类似 conda 24.1.2 的版本号

```

* **常用命令**：
  * 创建独立的新环境（指定 Python 版本）：`conda create -n myenv python=3.10`
  * 激活/切换到该环境：`conda activate myenv`
  * 退出当前环境：`conda deactivate`
  * 查看所有已创建的环境：`conda env list`

### 步骤 5：安装与使用 tmux

* **安装方法**：`sudo apt update && sudo apt install tmux`
* **验证方法**：`tmux -V`（注意大写 V）
* **预期输出**：
```bash
tmux 3.x # 或者是类似 tmux 3.3a 的版本号

```

* **常用命令**：
  * 创建一个指定名称的新会话（推荐）：`tmux new -s my_spark_job`
  * **断开（分离）当前会话**（让任务在后台运行）：按下快捷键 `Ctrl + B`，然后松开，再单独按一下 `D` 键。
  * 查看后台正在运行的所有会话：`tmux ls`
  * **重新接入（恢复）之前的会话**：`tmux a -t my_spark_job`
  * 彻底杀死/销毁某个会话：`tmux kill-session -t my_spark_job`

## 下一步
→ [30 环境配置](../30-environment-config/README.md)

## 故障排查表

| 症状 | 原因 | 解决 |
|---|---|---|
| （待写） | | |

更多问题见 [90 常见问题](../90-faq/README.md)。
