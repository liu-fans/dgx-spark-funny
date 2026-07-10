[English](../../en/30-environment-config/README.md) | **中文**
> 翻译状态：✅已同步 zh

# 30 基础环境配置

> 难度：⭐⭐ 进阶
> 预计时间：40 分钟
> 你将学会：Docker NGC 镜像、SSH、Docker镜像、HF镜像
> 前置条件：完成 [20 软件安装](../20-software-install/README.md)
> 🌐官方英文原文：https://docs.nvidia.com/dgx/dgx-spark/index.html

> 🚧 本章正在撰写中。

## 场景导入

当您的核心软件栈就绪后，下一步就是打通本地与服务器的连接，并优化日常开发的基础设施。本节将带您配置高效的日常开发环境：通过 SSH 免密登录实现笔记本对 Spark 的丝滑控制，配置 NVIDIA NGC 容器注册表以拉取官方高性能深度学习镜像，并针对国内网络环境配置 Docker 与 Hugging Face (HF) 的加速镜像源。这套配置完成后，您就能在自己的笔记本上如同操作本地机器一般，极其高效地调度 Spark 的强大算力。

## 分步操作

### 步骤 1：SSH 远程访问

为了避免每次连接都输入密码，我们将配置 SSH 密钥登录。

```bash
# 在你的笔记本上（Mac/Linux 或 Windows PowerShell）

# 1. 生成 SSH 密钥对（如果已有则跳过，一路回车即可）
ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. 将公钥复制到 Spark 服务器（请将 username 和 spark-ip 替换为实际值）
ssh-copy-id username@spark-ip

# 3. 尝试直接登录验证
ssh username@spark-ip

```

* **✅ 预期输出**：
直接进入 Spark 的终端提示符，不再提示输入密码：
```text
Welcome to NVIDIA DGX Spark Version 7.2.3 (GNU/Linux 6.11.0-1014-nvidia aarch64)
username@spark:~$ 

```


* **⚠️ 如果报错**：
* 提示 `Permission denied` 或依然要输密码：请检查服务器上的 `~/.ssh/authorized_keys` 权限是否为 `600`。
* 其他网络或环境阻断问题 → 请参考 [94 环境](https://www.google.com/search?q=../90-faq/94-environment.md)。

### 步骤 2：配置 Docker 权限
要在不使用 sudo 的情况下轻松管理容器，您必须位于 docker 组中。如果您选择跳过此步骤，则需要使用 sudo 运行 Docker 命令。

打开新终端并测试 Docker 访问。在终端中，运行：

```Bash
docker ps
```

如果您看到权限被拒绝错误（例如尝试连接到 Docker 守护进程套接字时权限被拒绝），请将您的用户添加到 docker 组，这样您就不需要使用 sudo 运行命令。

```Bash

sudo usermod -aG docker $USER
newgrp docker
```

### 步骤 3：配置 Docker NGC 镜像

NVIDIA GPU 加密及加速镜像大多托管在 NVIDIA GPU Cloud (NGC) 上，拉取前需要完成认证。

```bash
# 在 DGX Spark 上

# 1. 访问 nvcr.io 登录（密码请输入你在 NGC 申请的 API Key）
docker login nvcr.io
# Username: $oauthtoken
# Password: <你的NGC-API-KEY>

# 2. 测试拉取一个官方轻量级 PyTorch 镜像
docker pull nvcr.io/nvidia/pytorch:24.01-py3

```

* **✅ 预期输出**：
```text
$oauthtoken 用法正确，终端显示：
Login Succeeded

开始拉取镜像：
24.01-py3: Pulling from nvidia/pytorch
Digest: sha256:abcd...
Status: Downloaded newer image for nvcr.io/nvidia/pytorch:24.01-py3

```


* **⚠️ 如果报错**：
* 提示 `Unauthorized`：请确认用户名是否**严格为** `$oauthtoken`（带美元符号），且 API Key 没有复制错。
* 提示 `Network unreachable`：请检查 Spark 服务器的海外网络连通性。

### 步骤 4：配置 Docker 镜像

为了加速非 NGC 的公共镜像（如 Ubuntu、Python 等自建基础镜像）的拉取速度，建议配置国内官方加速源。

```bash
# 在 DGX Spark 上

# 1. 创建或编辑 Docker 配置文件
sudo nano /etc/docker/daemon.json

# 2. 写入以下配置（根据当时可用镜像源调整，此处以主流公有云加速器为例）
{
  "registry-mirrors": [
    "https://mirror.ccs.tencentyun.com",
    "https://hub-mirror.c.163.com"
  ]
  "features": {
    "containerd-snapshotter": true  # 支持断点续传
  }
}

# 3. 重启 Docker 服务使配置生效
sudo systemctl daemon-reload
sudo systemctl restart docker

```

* **✅ 预期输出**：
运行 `docker info`，在输出的末尾区域能够看到配置的镜像源：
```text
Registry Mirrors:
 https://mirror.ccs.tencentyun.com/
 https://hub-mirror.c.163.com/

```

* **⚠️ 如果报错**：
  * Docker 服务无法启动：通常是 `daemon.json` 的 JSON 语法格式写错（例如漏掉了逗号或括号未闭合），请使用 `sudo journalctl -u docker` 查看报错日志并修正。


### 步骤 5：配置 HF 镜像

在 Spark 上下载 Hugging Face 的 LLM 模型或数据集时，直接连接官方源可能较慢，建议配置国内的 `hf-mirror` 镜像。

```bash
# 在 DGX Spark 上

# 1. 在当前终端会话中设置临时环境变量进行测试
export HF_ENDPOINT="https://hf-mirror.com"

# 2. 使用之前安装的 huggingface-cli 测试下载一个轻量模型（如 config 文件）
hf download stabilityai/stable-diffusion-2-1 --include "config.json"

# 3. 确认无误后，将变量持久化到环境中
echo 'export HF_ENDPOINT="https://hf-mirror.com"' >> ~/.bashrc
source ~/.bashrc

```

* **✅ 预期输出**：
命令行中显示从 `hf-mirror.com` 解析并成功下载：
```text
Downloading…: 100%|███████████████████████████| 1.32k/1.32k [00:00<00:00, 4.12MB/s]
/home/username/.cache/huggingface/hub/models--stabilityai--stable-diffusion-2-1/.../config.json

```

* **⚠️ 如果报错**：
  * 提示 `Connection error` 或无法解析：请确认 `HF_ENDPOINT` 拼写正确（注意下划线），且没有多余的斜杠。若镜像源暂时维护，可尝试更换其他可用代理。

## 下一步
→ [40 实战项目](../40-hands-on-projects/README.md)（从 [41 Ollama](../40-hands-on-projects/41-ollama-inference/README.md) 开始）

## 故障排查表

| 症状 | 原因 | 解决 |
|---|---|---|
| （待写） | | |

更多问题见 [90 常见问题](../90-faq/README.md)。
