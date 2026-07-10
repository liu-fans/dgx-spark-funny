[English](../../../en/40-hands-on-projects/41-ollama-inference/README.md) | **中文**
> 翻译状态：✅已同步 zh

# 41 第一个 LLM 推理：用 Ollama 在 Spark 上跑大模型

> 难度：⭐ 入门
> 预计时间：20 分钟
> 你将学会：在 DGX Spark 上安装 Ollama、拉取模型、通过 API 调用做推理
> 前置条件：完成 [10 上电配置](../../10-power-on-setup/README.md) 与 [20 软件安装](../../20-software-install/README.md)
> 🌐官方英文原文：https://github.com/NVIDIA/dgx-spark-playbooks/blob/master/nvidia/ollama/README.md

---

## 场景导入

这是你在 DGX Spark 上完成的第一个 AI 任务。跑通 Ollama 推理，就证明设备的 GPU 能够正常加速大语言模型——后续所有实战案例都建立在「GPU 能跑推理」这个基础之上。

---

## 分步操作

### 步骤 1：检查 Ollama 是否已安装

先看看系统里有没有已经装好的 Ollama，避免重复安装。

```bash
# 在 DGX Spark 上
ollama --version
```

✅ 预期输出（已安装的情况）：

```
ollama version is 0.5.7
```

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| `ollama: command not found` | 系统尚未安装 Ollama | 正常情况，继续**步骤 2** 安装即可 |
| `ollama: command not found`（确认已装过） | 安装路径未加入 PATH | 运行 `source ~/.bashrc` 或重新打开终端 |

---

### 步骤 2：安装 Ollama

用 Ollama 官方一键安装脚本，它会自动下载二进制文件、注册 systemd 服务，无需手动配置。

```bash
# 在 DGX Spark 上
curl -fsSL https://ollama.com/install.sh | sh
```

✅ 预期输出（末尾几行）：

```
>>> Installing ollama to /usr/local/bin ...
>>> Creating ollama user ...
>>> Creating ollama systemd service ...
>>> Starting ollama service ...
>>> The Ollama API is now available at 127.0.0.1:11434
```

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| `curl: (7) Failed to connect to ollama.com` | 网络不通或 DNS 问题 | 检查 Spark 网络连接：`ping 8.8.8.8`；若 DNS 问题尝试 `ping ollama.com`；详见 → `../../90-faq/95-inference.md` |
| `Permission denied` | 当前用户无写入 `/usr/local/bin` 权限 | 脚本内部已含 `sudo`，若仍失败，手动执行 `sudo curl -fsSL https://ollama.com/install.sh | sudo sh` |

---

### 步骤 3：拉取模型

下载 Qwen 2.5 32B 模型——这是官方 playbook 推荐的、针对 Blackwell 架构 GPU 优化的模型。模型文件约 18 GB，下载时间取决于网络速度。

```bash
# 在 DGX Spark 上
ollama pull qwen2.5:32b
```

✅ 预期输出（拉取过程中的进度条）：

```
pulling manifest
pulling 58574f2e94b9: 100% ████████████████████████████  18 GB
pulling 53e4ea15e8f5: 100% ████████████████████████████  1.5 KB
pulling d18a5cc71b84: 100% ████████████████████████████  11 KB
pulling cff3f395ef37: 100% ████████████████████████████  120 B
pulling 3cdc64c2b371: 100% ████████████████████████████  494 B
verifying sha256 digest
writing manifest
success
```

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| `Error: pull failed: no space left on device` | Spark 存储空间不足 | 运行 `df -h` 查看磁盘占用，清理不需要的文件后重试；或换用更小模型 `ollama pull qwen2.5:7b`；详见 → `../../90-faq/95-inference.md` |
| `Error: model not found` | 模型名称拼写错误 | 确认模型名：`ollama list`（查看已下载的模型）或在 [Ollama Library](https://ollama.com/library) 搜索正确名称 |

---

### 步骤 4：通过 NVIDIA Sync 建立 SSH 隧道

Ollama 默认只监听 Spark 本机的 `127.0.0.1:11434`，你的笔记本无法直接访问。NVIDIA Sync 的「Custom Apps」功能可以建一条 SSH 隧道，把 Spark 上的 11434 端口映射到你笔记本的 `localhost:11434`，无需在网络上暴露端口。

**4.1 打开 NVIDIA Sync 设置界面**

在你的笔记本上，点击系统托盘（任务栏右下角）的 NVIDIA Sync 图标，然后点击右上角的齿轮图标打开设置窗口，切换到 **Custom** 标签页。

![](assets/04-sync-settings.png)

**4.2 添加自定义应用**

点击 **Add New** 按钮，按下表填写配置：

| 字段 | 填写值 |
|------|--------|
| Name | `Ollama Server` |
| Port | `11434` |
| Auto open in browser | 不勾选（这是 API 接口，不是网页） |
| Start Script | 留空 |

填写完成后点击 **Add** 保存。

![](assets/04-sync-add.png)

**4.3 启动隧道**

再次点击系统托盘的 NVIDIA Sync 图标，在 **Custom** 区域找到刚创建的 **Ollama Server**，点击它即可激活隧道。当状态指示器显示已连接时，隧道即建立成功。

![](assets/04-sync-activate.png)

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| 点击后无反应 / 状态一直 "connecting" | NVIDIA Sync 与 Spark 连接不稳定 | 检查 Sync 主界面是否显示 Spark 在线；尝试重启 NVIDIA Sync；详见 → `../../90-faq/97-network-multinode.md` |
| "Port already in use" | 笔记本本地 11434 端口被占用 | 关闭占用该端口的程序（`lsof -i :11434` 或 `netstat -ano \| findstr 11434`），或修改 Custom App 的端口为其他值 |


**👀 4.4 补充：**

您还可以通过修改 OLLAMA_HOST 环境变量，让 Ollama 监听所有网络接口（`0.0.0.0`）。

#### 方法 1：作为系统服务持久生效（推荐）

如果你的 Ollama 是通过官方脚本安装的，它通常作为一个 systemd 服务在后台运行。我们需要修改这个服务的配置文件。

```bash
# 在 DGX Spark 上

# 1. 使用 systemctl 编辑 ollama 服务配置
sudo systemctl edit ollama.service

```

此时会打开一个文本编辑器。请在编辑器中**直接输入**以下内容（如果已有 `[Service]`，请确保不要重复，合并即可）：

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"

```

> **💡 提示：**
> * `0.0.0.0` 表示允许任何外部 IP 访问这台机器的 Ollama 服务。
> * `11434` 是 Ollama 的默认端口，你也可以根据需要修改它。
> 
 

保存并退出编辑器（如果默认使用的是 nano，按 `Ctrl + O` 保存，再按 `Ctrl + X` 退出）。

```bash
# 2. 重新加载 systemd 配置并重启 Ollama 服务
sudo systemctl daemon-reload
sudo systemctl restart ollama

```

#### 方法 2：在当前终端临时生效（仅用于测试）

如果你是通过命令行直接运行 `ollama serve`，而不是通过系统服务，可以直接在终端设置环境变量。

```bash
# 在当前会话中设置环境变量
export OLLAMA_HOST="0.0.0.0:11434"

# 启动服务
ollama serve

```

---

### 步骤 5：从笔记本验证 API 连通性

隧道建立后，在你的笔记本上用 curl 调用 Ollama API 发送一条聊天请求，验证端到端的推理链路是否通畅。

```bash
# 在你的笔记本上
curl http://localhost:11434/api/chat -d '{
  "model": "qwen2.5:32b",
  "messages": [{
    "role": "user",
    "content": "用一句话介绍 DGX Spark。"
  }],
  "stream": false
}'
```

✅ 预期输出（返回 JSON 格式的推理结果）：

```json
{
  "model": "qwen2.5:32b",
  "created_at": "2025-10-20T12:30:45.123Z",
  "message": {
    "role": "assistant",
    "content": "DGX Spark 是 NVIDIA 推出的搭载 GB10 Blackwell GPU 的紧凑型 AI 超级计算机，专为本地大模型推理与开发设计。"
  },
  "done": true,
  "total_duration": 1845000000,
  "load_duration": 210000000,
  "prompt_eval_count": 15,
  "prompt_eval_duration": 150000000,
  "eval_count": 42,
  "eval_duration": 1484000000
}
```

看到 `"done": true` 和 `message.content` 中的回复文字，说明从笔记本到 Spark 的完整推理链路已经跑通。

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| `curl: (7) Failed to connect to localhost port 11434: Connection refused` | SSH 隧道未激活或已断开 | 回到**步骤 4.3**，确认 NVIDIA Sync 中 Ollama Server 隧道状态为已连接；详见 → `../../90-faq/95-inference.md` |
| `{"error":"model 'qwen2.5:32b' not found"}` | 模型未成功拉取或名称不匹配 | 回到 Spark 上运行 `ollama list` 确认模型存在，必要时重新 `ollama pull qwen2.5:32b` |

---

## 验证

用以下命令列出 Spark 上所有已下载的模型，确认 `qwen2.5:32b` 出现在列表中即可：

```bash
# 在你的笔记本上
curl http://localhost:11434/api/tags
```

✅ 预期输出：

```json
{
  "models": [
    {
      "name": "qwen2.5:32b",
      "model": "qwen2.5:32b",
      "size": 18987803648,
      "digest": "58574f2e94b9...",
      "details": {
        "family": "qwen2",
        "parameter_size": "32.8B",
        "quantization_level": "Q4_K_M"
      }
    }
  ]
}
```

能看到模型列表，说明安装、拉取、隧道、API 全链路均已就绪。

---

## 下一步

推理 API 已经跑通，但用 curl 聊天不太方便。→ [42 Open WebUI](../42-open-webui/README.md) 教你用 Docker 部署一个类似 ChatGPT 的网页聊天界面，连接 Ollama 后端，获得更好的对话体验。

---

## 故障排查表

| 症状 | 原因 | 解决 |
|------|------|------|
| 笔记本 `curl localhost:11434` 返回 Connection refused | NVIDIA Sync 隧道未启动 | 在 Sync 中点击 Ollama Server 激活隧道；详见 → `../../90-faq/95-inference.md` |
| `ollama pull` 报磁盘空间不足 | Spark 存储空间不够 | `df -h` 查看磁盘；清理空间或换用更小模型（如 `qwen2.5:7b`） |
| 安装后 `ollama: command not found` | 安装路径不在 PATH 中 | 重新打开终端，或执行 `source ~/.bashrc`；详见 → `../../90-faq/92-system-os.md` |
| API 返回 `model not found` | 模型未拉取或名称错误 | 在 Spark 上运行 `ollama list` 确认模型名称 |
| 推理速度很慢（每秒不到 10 token） | 模型过大导致显存溢出，回退到 CPU | 运行 `nvidia-smi` 查看 GPU 显存占用；换用更小模型或检查是否其他进程占满显存；详见 → `../../90-faq/98-performance.md` |
| NVIDIA Sync 中找不到 Custom 标签页 | Sync 版本过旧 | 升级 NVIDIA Sync 到最新版本；详见 → `../../90-faq/97-network-multinode.md` |
