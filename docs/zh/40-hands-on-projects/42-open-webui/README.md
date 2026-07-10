[English](../../../en/40-hands-on-projects/42-open-webui/README.md) | **中文**
> 翻译状态：✅已同步 zh

# 42 WebUI 聊天界面：用 Open WebUI 给 Ollama 加图形界面

> 难度：⭐⭐ 进阶
> 预计时间：30 分钟
> 你将学会：用 Docker 跑 Open WebUI 容器、连接 Ollama 后端、通过浏览器对话
> 前置条件：完成 [41 Ollama 推理](../41-ollama-inference/README.md)（依赖 Ollama 后端）与 [30 环境配置](../../30-environment-config/README.md)（Docker）
> 🌐官方英文原文：https://github.com/NVIDIA/dgx-spark-playbooks/blob/master/nvidia/open-webui/README.md

---

## 场景导入

案例 41 跑通了 Ollama 推理 API，但用 `curl` 聊天体验很差。本案例用 Docker 部署 **Open WebUI**——一个类似 ChatGPT 的网页聊天界面——连接已有的 Ollama 后端，让你（和团队）在浏览器里就能用 Spark 跑模型。这也是你第一次在 Spark 上用 Docker 跑服务，为后续容器化案例打基础。

---

## 分步操作

### 步骤 1：确认 Ollama 后端在运行

Open WebUI 只是「前端」，模型推理仍由 Ollama 完成。先确认 Ollama 服务正常、且至少有一个模型。

```bash
# 在 DGX Spark 上
ollama list
```

✅ 预期输出（列出已下载的模型）：

```
NAME            ID              SIZE      MODIFIED
qwen2.5:32b     58574f2e94b9    18 GB     2 hours ago
```

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| `ollama: command not found` | 还没装 Ollama | 先完成 [41 Ollama 推理](../41-ollama-inference/README.md) |
| 列表为空 | 没有拉模型 | 回到案例 41 执行 `ollama pull qwen2.5:32b` |

---

### 步骤 2：用 Docker 运行 Open WebUI 容器

Open WebUI 官方提供 Docker 镜像。下面这条命令会以后台方式启动容器，把容器内的 Web 服务端口映射到 Spark 的 3000 端口，并让容器通过 `host.docker.internal` 访问宿主机上的 Ollama 服务。

```bash
# 在 DGX Spark 上
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

> 📝 命令解读（每行的含义，方便新手理解）：
> - `-d`：后台运行容器。
> - `-p 3000:8080`：把容器内 8080 端口映射到 Spark 的 3000 端口。
> - `--add-host=host.docker.internal:host-gateway`：让容器内能通过这个名字访问宿主机（Spark 本身）。
> - `-e OLLAMA_BASE_URL=...`：告诉 Open WebUI 去哪里找 Ollama（即宿主机的 11434）。
> - `-v open-webui:/app/backend/data`：用数据卷保存聊天记录与账号，重启不丢。
> - `--name open-webui`：给容器起个好记的名字，方便后续管理。
> - `--restart always`：Spark 重启后自动拉起容器。
> - 最后一行是镜像名。

> ⚠️ **TODO 待核实**：官方 playbook 可能针对 Spark 的 GPU/网络有定制参数（如挂载 GPU、调整端口）。请在动手前对照 [🌐官方英文原文](https://github.com/NVIDIA/dgx-spark-playbooks/blob/master/nvidia/open-webui/README.md) 确认参数，本文为通用配置。

✅ 预期输出（返回一串容器 ID）：

```
a1b2c3d4e5f6...
```

确认容器在运行：

```bash
# 在 DGX Spark 上
docker ps --filter name=open-webui
```

✅ 预期输出（STATUS 一列为 `Up ...`，端口 `0.0.0.0:3000->8080/tcp`）：

```
CONTAINER ID   IMAGE                                ...   STATUS         PORTS                  NAMES
a1b2c3d4e5f6   ghcr.io/open-webui/open-webui:main   ...   Up 30 seconds  0.0.0.0:3000->8080/tcp open-webui
```

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| `docker: command not found` | 未装 Docker 或未配置 | 完成 [30 环境配置](../../30-environment-config/README.md)；详见 → `../../90-faq/94-environment.md` |
| `docker: permission denied` | 当前用户不在 docker 组 | `sudo usermod -aG docker $USER`，然后**注销重新登录**；详见 → `../../90-faq/94-environment.md` |
| `port is already allocated` | 3000 端口被占用 | 换个端口，如 `-p 3001:8080`；后续步骤端口随之更改 |
| `image not found` / 拉取失败 | 网络/DNS 问题 | 检查 Spark 网络；必要时配置 Docker 镜像加速；详见 → `../../90-faq/94-environment.md` |

---

### 步骤 3：通过 NVIDIA Sync 建立到 WebUI 的隧道

和案例 41 一样，Open WebUI 跑在 Spark 上，笔记本默认访问不到。用 NVIDIA Sync 建一条 SSH 隧道，把 Spark 的 3000 端口映射到笔记本本地。

**3.1 打开 NVIDIA Sync 设置**

在笔记本上点击系统托盘的 NVIDIA Sync 图标 → 齿轮图标（设置）→ **Custom** 标签页。

![](assets/03-sync-settings.png)

**3.2 添加自定义应用**

点 **Add New**，按表填写：

| 字段 | 填写值 |
|------|--------|
| Name | `Open WebUI` |
| Port | `3000` |
| Auto open in browser | 勾选（这是网页，希望自动打开） |
| Start Script | 留空 |

保存后点击 **Add**。

![](assets/03-sync-add.png)

**3.3 启动隧道**

再次点击系统托盘的 NVIDIA Sync 图标，在 **Custom** 区域点击 **Open WebUI** 激活隧道。状态指示为已连接即成功。

![](assets/03-sync-activate.png)

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| 点击后无反应 | Sync 与 Spark 连接不稳 | 确认 Spark 在线；重启 NVIDIA Sync；详见 → `../../90-faq/97-network-multinode.md` |
| 浏览器打开后报 `Site can't be reached` | 容器还没完全启动 | 等待约 30 秒后刷新；或在 Spark 上用 `docker logs open-webui` 看是否就绪 |

---

### 步骤 4：首次注册与登录

隧道建立后，浏览器会自动打开 Open WebUI 页面（若没自动打开，手动访问 `http://localhost:3000`）。

**4.1 注册管理员账号**

首次访问会让你注册——**第一个注册的账号自动成为管理员**。填入用户名、邮箱、密码（这是 Open WebUI 自己的本地账号体系，与 NVIDIA 无关）。

![](assets/04-first-register.png)

**4.2 登录**

用刚注册的账号登录，进入主界面。

⚠️ 如果报错：

| 报错信息 | 原因 | 快速修复 |
|---------|------|---------|
| 注册后提示连接 Ollama 失败 | 容器内访问不到 Ollama | 回到**步骤 1**确认 `ollama list` 正常；检查步骤 2 的 `OLLAMA_BASE_URL` 与 `--add-host` 参数是否正确；详见 → `../../90-faq/94-environment.md` |

---

### 步骤 5：选择模型并对话

**5.1 新建对话**

登录后点击左上角「New Chat」或侧边栏的「+」。

**5.2 选择模型**

在顶部下拉框选择 `qwen2.5:32b`（即案例 41 拉取的模型）。如果看不到模型，说明 Ollama 连接有问题，回到步骤 1、4 检查。

![](assets/05-select-model.png)

**5.3 发送消息**

在输入框输入「用一句话介绍 DGX Spark」，回车发送。

✅ 预期输出：界面内出现流式的中文回复，底部状态栏显示 token 生成速度。能流畅对话，说明 WebUI ↔ Ollama ↔ GPU 全链路打通。

---

## 验证

确认整个链路：
1. 浏览器能打开 `http://localhost:3000` 并登录。
2. 顶部模型下拉框能看到 `qwen2.5:32b`。
3. 发送消息能收到模型回复。

三条都满足即本案例成功。在 Spark 上可随时查看容器状态：

```bash
# 在 DGX Spark 上
docker ps --filter name=open-webui
docker logs --tail 20 open-webui
```

---

## 下一步

你已经有了一个能用的网页聊天界面。接下来可以：
- → 回到 [40 实战项目索引](../README.md) 选择下一个案例（如 43 vLLM 高性能推理）。
- → 探索 Open WebUI 的高级功能：上传文档做 RAG、多用户管理、API Key 调用等（见 Open WebUI 官方文档）。

---

## 故障排查表

| 症状 | 原因 | 解决 |
|------|------|------|
| 浏览器打不开 `localhost:3000` | NVIDIA Sync 隧道未启动 / 容器未起 | 在 Sync 激活 Open WebUI；在 Spark 上 `docker ps` 看容器是否 `Up` |
| 容器一启动就退出（`docker ps -a` 里 STATUS 为 Exited） | 启动参数错误或端口冲突 | `docker logs open-webui` 看报错；常见是端口占用或镜像拉取不完整 |
| 模型下拉框为空 | Open WebUI 没连上 Ollama | 确认步骤 2 的 `OLLAMA_BASE_URL` 与 `--add-host`；在 Spark 上 `ollama list` 确认有模型 |
| 回复很慢或报 GPU 相关错误 | 模型未加载到 GPU | `nvidia-smi` 看 GPU 占用；确认 Ollama 在用 GPU；详见 → `../../90-faq/98-performance.md` |
| 重启 Spark 后 WebUI 丢数据 | 未用数据卷 | 确认步骤 2 带了 `-v open-webui:/app/backend/data`；本案例命令已包含 |

> 📌 想彻底卸载 Open WebUI？`docker rm -f open-webui && docker volume rm open-webui`。
