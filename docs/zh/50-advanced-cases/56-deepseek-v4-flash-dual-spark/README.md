[English](../../../en/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md) | **中文**
> 翻译状态：✅已同步 zh

# 56 双机部署 DeepSeek-V4-Flash-0731（2× DGX Spark，TP=2）

> 难度：⭐⭐⭐ 高级
> 预计时间：90–150 分钟（含镜像构建与模型下载，主要耗时在这两步）
> 你将学会：把两台 DGX Spark 组成 TP=2 集群，用 vLLM + DSpark 投机解码 + 1M 上下文 NVFP4 KV 缓存部署 DeepSeek-V4-Flash-0731
> 前置条件：完成 [41 第一个 LLM 推理](../../40-hands-on-projects/41-ollama-inference/README.md)；两台 DGX Spark 均完成 [10 上电配置](../../10-power-on-setup/README.md) 与 [20 软件安装](../../20-software-install/README.md)，并能经 fabric 互联（见步骤 1–2）。
> 🌐第三方社区原文（部署 recipe）：https://github.com/tonyd2wild/DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark
> 🌐官方原文（双机 NCCL 互联）：https://build.nvidia.com/spark/nccl/stacked-sparks
> 🌐官方原文（CX-7 网络配置）：https://developer.nvidia.cn/build-spark/multi-sparks-through-switch
>
> ℹ️ 本章的**部署 recipe** 来自上方**社区仓库**（非 NVIDIA 官方）；**双机 NCCL 互联**部分参考 NVIDIA 官方 stacked-sparks 指南。recipe 本身 self-contained：部署 = `git clone` 它 + 改一个 `.env` + 跑 3 个脚本。本章不复制其脚本，只带你理解每一步在做什么。

---

## 场景导入

单台 DGX Spark 有 128 GB 统一内存，跑百亿参数模型推理没问题（见 [案例 41](../../40-hands-on-projects/41-ollama-inference/README.md)）。但当你想同时要三样东西——**DeepSeek-V4-Flash 全量权重 + 1M（百万级）超长上下文 + 多并发**——单机的显存/内存就捉襟见肘了。

社区 recipe 的解法是用**两台 Spark 组成张量并行（TP=2）集群**，再叠加三项技术把单机预算压下来：

- **NVFP4 KV 缓存**（`nvfp4_ds_mla`）：把注意力 KV 缓存压到 4 比特浮点，大幅延长可承载的上下文长度；
- **DSpark 投机解码**：用一个轻量草头模型「猜」若干 token，主模型批量验证，提升每秒生成 token 数；
- **vLLM 多机（mp 后端，2 节点）**：把模型张量切到两台 GPU 上协同推理。

跑通后你会得到一个 OpenAI 兼容的 API（`http://<head>:8888/v1`），可接 [42 Open WebUI](../../40-hands-on-projects/42-open-webui/README.md) 等前端。

> ℹ️ 本章的**双机直连**采用 NVIDIA 官方 stacked-sparks 指南验证过的拓扑：两台 CX-7 之间用 **QSFP 线缆直连**（一根即可跑满单口带宽）。下方步骤 1–2 据此组织；社区 recipe 自带的 NCCL 参数是按交换机环境调的，步骤 5 会说明如何按你的直连接口改。

---

## 架构

```
   ┌───────────────┐
   │   你的笔记本    │  curl / 浏览器 / Open WebUI
   │  (client)     │
   └───────┬───────┘
           │  HTTP  OpenAI 兼容 API
           ▼
   ┌─────────────────────────────────┐
   │   Head 节点（DGX Spark #1）       │
   │   · vLLM 主进程 · rank 0         │
   │   · 对外 API  0.0.0.0:8888       │
   │   · MASTER_ADDR = head 的 fabric IP │
   └────────────────┬────────────────┘
                    │  CX-7 200G 直连 fabric（RoCE，走 NCCL）
                    │  专网示例：192.168.100.0/24   MASTER_PORT=25440
                    ▼
   ┌─────────────────────────────────┐
   │   Worker 节点（DGX Spark #2）     │
   │   · vLLM rank 1（worker 先启动）  │
   └─────────────────────────────────┘
```

- **主路径（本案例）**：两台 CX-7 之间用 **QSFP 线缆直连**（NVIDIA 官方 stacked-sparks 方案，单根线跑满单口 200G；插两根线则需给四个 RoCE 接口都配 IP 才能拿满聚合带宽），分配一个专用小网段。
- **回退路径**：若你已有交换机，也可改用参考仓库实测的**交换机 fabric**（MikroTik CRS812，同网段），配置思路一致。

---

## 分步操作

> 约定：选一台 Spark 作 **head**（跑 vLLM 主进程、对外提供 `:8888` API），另一台作 **worker**。下面命令会标注在哪一台、还是两台都执行。

### 步骤 1：物理直连与网卡识别

**做什么 + 为什么**：TP=2 的两台 GPU 要经高速 fabric 交换中间张量，必须走 DGX Spark 自带的 **ConnectX-7（200 Gbps）网卡**，而不是 10 GbE 管理口。DGX Spark 的 CX-7 端口出厂为 **RoCE**（RDMA over Converged Ethernet）模式——这点很关键，决定了后面 NCCL 参数怎么填。先用一根 **QSFP 线缆**把两台的 CX-7 口直连起来（官方 stacked-sparks 指南确认：单根 QSFP 即可跑满单口 200G；插两根则需给四个 RoCE 接口都配 IP 才能拿满聚合带宽）。

物理连好后，在两台上分别查 CX-7 设备与对应接口名：

```bash
# 在 DGX Spark 上（head 与 worker 均执行）
# 1) 确认 ConnectX-7 在位
lspci | grep -i mellanox

# 2) 关键：用 ibdev2netdev 看 RoCE 端口 → 网络接口名的映射，并确认端口 Up
ibdev2netdev
```

✅ 预期输出（示意，**接口名以你实机为准**；注意设备名前缀是 `roce`，说明是 RoCE 而非 IB 模式）：

```
rocep1s0f0 port 1 ==> enp1s0f0np0 (Up)       ← 直连用这根，Up 表示链路已通
rocep1s0f1 port 1 ==> enp1s0f1np1 (Down)
roceP2p1s0f0 port 1 ==> enP2p1s0f0np0 (Up)
roceP2p1s0f1 port 1 ==> enP2p1s0f1np1 (Down)
```

记下两台都 **Up** 的接口名（示例 `enp1s0f0np0` 与 `enP2p1s0f0np0`，两个都要配），并确认链路已协商到 200G：

```bash
# 在 DGX Spark 上（head 与 worker 均执行）
sudo ethtool <FABRIC_IF> | grep Speed
```

✅ 预期输出：`Speed: 200000Mb/s`。

给 fabric 接口配持久 IP 有两种方式，对应官方指南第 5 步的 **4.1 脚本** 与 **4.2 手动 IP 寻址**——二选一即可。

> ℹ️ 下面示例沿用官方指南的 `192.168.100.0/24` 网段：head = `192.168.100.10`、worker = `192.168.100.12`（对应官方 Node 1 / Node 2 的第一个端口）。你可自选网段，两台同网段即可。

#### 方式 A：集群网络配置脚本（官方 4.1）

官方 `spark_cluster_setup` 脚本一条龙搞定：给各 Spark 配 fabric IP、建节点间免密 SSH、校验多机通信、跑 NCCL 带宽测试。**用脚本可跳过方式 B，以及步骤 3 里的免密 SSH 配置**（脚本已含）。

```bash
# 在 DGX Spark 上（仅 head）
git clone https://github.com/NVIDIA/dgx-spark-playbooks.git
cd dgx-spark-playbooks/nvidia/multi-sparks-through-switch/assets/spark_cluster_setup
# 按该目录 README.md 的说明执行；典型用法（具体参数以 README 为准）：
./spark_cluster_setup --run-setup
```

✅ 预期输出：脚本依次完成 IP 配置、SSH 互信、连通性校验、NCCL `all_gather` 带宽测试，末尾打印汇总。

> ℹ️ 该脚本面向「交换机 + 多节点」集群设计；对双机直连，其**网络配置与校验部分同样适用**，只是物理拓扑不同。节点数、IP、角色等参数以脚本目录 README 为准。

#### 方式 B：手动 IP 寻址（官方 4.2 之「3. 手动 IP 寻址」）

不用脚本就手动写 netplan。文件 `/etc/netplan/40-cx7.yaml`，直连两台无 DHCP，用手动分配。

**head** 上：

```bash
# 在 DGX Spark 上（仅 head）
sudo tee /etc/netplan/40-cx7.yaml > /dev/null <<EOF
network:
  version: 2
  ethernets:
    enp1s0f0np0:           # 示例里 (Up) 的接口名，以你 ibdev2netdev 输出为准
      addresses:
        - 192.168.100.10/24
      dhcp4: no
      mtu: 9000
    enP2p1s0f0np0:
      addresses:
        - 192.168.100.11/24
      dhcp4: no
      mtu: 9000
EOF
sudo chmod 600 /etc/netplan/40-cx7.yaml
sudo netplan apply
```

**worker** 上（IP 换成 `.12`）：

```bash
# 在 DGX Spark 上（仅 worker）
sudo tee /etc/netplan/40-cx7.yaml > /dev/null <<EOF
network:
  version: 2
  ethernets:
    enp1s0f0np0:
      addresses:
        - 192.168.100.12/24
      dhcp4: no
      mtu: 9000  # Jumbo Frames提高吞吐,如果使用交换机可设置为9216
    enP2p1s0f0np0:
      addresses:
        - 192.168.100.13/24
      dhcp4: no
      mtu: 9000
EOF
sudo chmod 600 /etc/netplan/40-cx7.yaml
sudo netplan apply
```

| 角色 | fabric 接口 | fabric IP | 用途 |
|------|-------------|-----------|------|
| head | `<FABRIC_IF>` | `192.168.100.10` | 同时是 `MASTER_ADDR`、对外 API 主机 |
| worker | `<FABRIC_IF>` | `192.168.100.12` | worker-first 启动后等待 head 连接 |


验证 IP 已生效并测连通（两种方式都执行一下）：

```bash
# 在 DGX Spark 上（head 与 worker 均执行）—— 确认 IP 已配上
ip addr show <FABRIC_IF> | grep -w inet

# 在 DGX Spark 上（仅 head）—— ping 对端
ping -c 3 192.168.100.12
```

✅ 预期输出：`ip addr` 显示 `192.168.100.x/24`；`ping` 为 `0% packet loss`。

> ⚠️ 注意：请确认改的是 CX-7 fabric 口而非管理口，避免把自己 SSH 顶掉。若用交换机且配了 DHCP，可把 manual 换成 `dhcp4: true`（或 Link-Local）。完整的多节点配置、DHCP/Link-Local 选项与回滚（`sudo rm /etc/netplan/40-cx7.yaml && sudo netplan apply`）见 NVIDIA 官方 [multi-sparks-through-switch](https://developer.nvidia.cn/build-spark/multi-sparks-through-switch) 第 5 步——**其基础网络配置对直连同样适用**，只是物理拓扑从「各自接交换机」变成「两两直连」。

> 由于GB10 芯片无法为单个设备提供超过 x4 宽度的 PCIe 通道。因此为了实现 200 Gbps 的传输速率，将启用 ConnectX-7 的 socket 直通，把两条独立的 x4 PCIe 链路聚合起来，从而共同达到 200 Gbps 的带宽。而 ConnectX-7 网卡在 Socket Direct 模式下，分别由 GB10 SoC 的两条独立 PCIe x4 链路（我们称之为路径 A 和路径 B）驱动，所以会把每一个物理接口识别成两个 PCIe 设备，进而对应两个逻辑接口。经由每个 PCIe x4 的连接，只有 100 Gbps，无法满足 200 Gbps 的传输需求，在配置网络和构建流量时，要实现完整的 200 Gbps 带宽必须同时使用这两条链路（路径 A 和路径 B）——即使只用一个物理接口，也需确保两路流量都被激活。
![](assets/01-logicport.jpg)

---

### 步骤 2：NCCL fabric 连通性验证（直连）

**做什么 + 为什么**：在跑又长又重的 DeepSeek 部署前，先用一个轻量的 NCCL `all_gather` 测试确认两台 GPU 之间的 200G fabric 真的通了、带宽达标。这一步用 NVIDIA 官方 stacked-sparks 指南提供的脚本：它会在两台自动编译 NCCL（v2.30.7-1，匹配 Blackwell `sm_121`）与测试程序，再跑一次 `all_gather_perf`。

下载官方辅助脚本（head 上）：

```bash
# 在 DGX Spark 上（仅 head）
curl -fsSL https://raw.githubusercontent.com/NVIDIA/dgx-spark-playbooks/refs/heads/main/nvidia/nccl/assets/setup.sh -o setup.sh
curl -fsSL https://raw.githubusercontent.com/NVIDIA/dgx-spark-playbooks/refs/heads/main/nvidia/nccl/assets/launch.sh -o launch.sh
```

在两台编译 NCCL 与测试程序（脚本会经 SSH 同时在 worker 上编译）：

```bash
# 在 DGX Spark 上（仅 head）
# 参数是 worker 上可被 head SSH 到的 IP（官方示例用管理网 IP）
bash setup.sh <WORKER_SSH_IP>
```

跑直连拓扑的 `all_gather` 测试：

```bash
# 在 DGX Spark 上（仅 head）
bash launch.sh --topology direct <HEAD_SSH_IP> <WORKER_SSH_IP>
```

✅ 预期输出：`all_gather_perf` 跑完、无报错，各 size 的聚合带宽（`algbw`）接近 200 Gbps 线速。看到这个就说明两机 NCCL/RoCE 链路可用。

> ℹ️ 想进一步压满 200G：可手动跑大 buffer —— 进入 `~/nccl-tests/build/` 执行 `./all_gather_perf -b 16G -e 16G -f 2`（参数取自官方指南）。脚本设的 `NCCL_SOCKET_IFNAME` 等指向两台共用的控制接口，数据走 RoCE HCA；`mpirun` 完整参数见官方指南。
>
> ⚠️ 注意：这一步只是「体检」，编译出的 `~/nccl/` 与 `~/nccl-tests/` 是独立的，**不会**影响后面 DeepSeek 镜像自带的 NCCL。验证通过即可进入步骤 3；不需要时可用 `rm -rf ~/nccl/ ~/nccl-tests/` 清理。

---

### 步骤 3：两台各自准备运行环境

**做什么 + 为什么**：两台都要有 Docker + NVIDIA 容器运行时（[20 软件安装](../../20-software-install/README.md) 应已装好）、GPU 可被容器调用；此外 head 要能免密 SSH 到 worker（启动时 head 会经 SSH 把 worker 进程拉起来——步骤 1 的 *Connect two Sparks* playbook 也含免密 SSH 配置）。

```bash
# 在 DGX Spark 上（head 与 worker 均执行）
# 1) 确认 GPU 可见
nvidia-smi

# 2) 确认 Docker 与 NVIDIA 运行时可用
docker info | grep -i runtime
```

✅ 预期输出：`nvidia-smi` 列出 GPU；`docker info` 的 runtime 行里能看到 `nvidia`。

配置 head → worker 免密 SSH（若尚未配置）：

```bash
# 在 DGX Spark 上（仅 head）
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519      # 已有可跳过
ssh-copy-id <用户名>@<WORKER_SSH_IP>                  # 推公钥到 worker,WORKER_SSH_IP为200G网络IP
ssh <用户名>@<WORKER_SSH_IP> 'echo ok && hostname'    # 验证免密
```

✅ 预期输出：直接打印 `ok` 和 worker 主机名，**不再要求输入密码**。

> ⚠️ 注意：部署运行时容器需要 `network_mode: host`、`ipc: host`、`shm_size: 64gb`、挂载 `/dev/infiniband` 等高权限（仓库 compose 已内置）。这些设置会放宽容器隔离，仅在你信任的内网两机上使用。

---

### 步骤 4：Clone recipe 仓库（两台）

**做什么 + 为什么**：部署脚本与 compose 文件都在社区 recipe 仓库里，两台都要拉一份（脚本会在各自机器上本地执行）。

```bash
# 在 DGX Spark 上（head 与 worker 均执行）
git clone https://github.com/tonyd2wild/DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark.git
cd DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark
```

✅ 预期输出：正常 clone 完成，进入仓库目录；`ls` 能看到 `build-dspark-vllm-runtime.sh`、`prepare-dspark-model-cache.sh`、`start-deepseek-v4-flash-dspark.sh`、`.env.dspark.example` 等文件。

---

### 步骤 5：配置 `.env.dspark`（以 head 为主）

**做什么 + 为什么**：recipe 用一个 `.env.dspark` 集中描述「谁是 head、谁是 worker、fabric 怎么走、模型缓存放哪」。从模板复制一份再按你的环境改。

```bash
# 在 DGX Spark 上（仅 head，先在这里编辑）
cp .env.dspark.example .env.dspark
```

需要按实机修改的关键字段（**字段名以仓库模板为准**）：

| 字段 | 含义 | 直连环境示例值 |
|------|------|----------------|
| `WORKER_HOST` | worker 的 fabric IP | `192.168.100.12` |
| `WORKER_SCRIPT_DIR` | worker 上仓库目录绝对路径 | 留空表示与 head 同构的 `.../DeepSeek-...-2x-DGX-Spark` |
| `MASTER_ADDR` | head 的 fabric IP（NCCL 会合地址） | `192.168.100.10` |
| `NCCL_SOCKET_IFNAME` | 两台共用的 fabric 控制接口名 | 步骤 1 的 `<FABRIC_IF>`（如 `enp1s0f0np0`） |
| `NCCL_IB_HCA` | RoCE 网卡名（可选，留空让 NCCL 自动选） | 用 `ibdev2netdev`/`ibstat` 查到的设备，如 `mlx5_0` |
| `NCCL_IB_GID_INDEX` | RoCE 的 GID 索引（仅指定 HCA 时才需对） | 按你的端口调（仓库用 `3`） |
| `HF_CACHE` / `WORKER_HF_CACHE` | 两台的 HuggingFace 缓存目录 | 自定义可写路径 |
| `VLLM_HOST_IP` / `WORKER_VLLM_HOST_IP` | **主节点/工作节点** 供 vLLM 通信的 IP | 同 fabric IP |
| `NODE_RANK` | 节点唯一编号 | 主节点为0，工作节点按需设置  |
| `HEADLESS`  |  | 主节点留空，工作节点为1 |

服务侧默认值（**引自仓库**，一般无需改，了解含义即可）：

| 默认项 | 值 | 含义 |
|--------|-----|------|
| `VLLM_HOST` | `0.0.0.0` | API 监听所有网卡 |
| `MAX_MODEL_LEN` | `1048576` | 支持的最大上下文 = 1M token |
| `MAX_NUM_SEQS` | `12` | 最大并发序列数（随 profile 而变） |
| `GPU_MEMORY_UTILIZATION` | `0.85` | 显存占用上限 |
| `MTP_NUM_TOKENS` | `3`（新基准里 `5`） | DSpark 每步投机生成的 token 数 |

> ℹ️ 关于 NCCL 参数：步骤 2 的官方指南用管理网接口做控制面、RoCE HCA 做数据面。这里请把 `NCCL_SOCKET_IFNAME` 填成步骤 1 找到的 fabric 接口 `<FABRIC_IF>`（两台必须同名），数据面交给 NCCL 自动发现的 RoCE HCA。仓库模板里的 `eth0` / `mlx5_0` / `3` 是其交换机环境的值，**直接照抄多半不对**，按你 `ibdev2netdev` 的结果改。
>
> ℹ️ 编辑完成后，把这份 `.env.dspark` **同样复制一份到 worker** 的仓库目录（路径与 `WORKER_SCRIPT_DIR` 一致）。两台的 `.env.dspark` 内容需保持一致。

---

### 步骤 6：构建 vLLM + DSpark 运行时镜像（两台各一次）

**做什么 + 为什么**：recipe 用一个分阶段 Dockerfile 把 vLLM、DSpark 集成、NVFP4 kernel 等打包成一个运行时镜像。**两台必须构建出一致的镜像**，否则 TP=2 时两端算子对不齐。

```bash
# 在 DGX Spark 上（head 与 worker 均执行，各自本地构建）
./build-dspark-vllm-runtime.sh
```

✅ 预期输出：脚本依次构建 base overlay 与 Stage C NVFP4 镜像，末尾打印镜像 tag。构建耗时较长。

> ⚠️ 注意：构建过程会下载 ghcr.io/bjk110/vllm-spark:unholy-fusion-prod-ready 镜像，国内下载速度慢，可提前通过镜像站下载 ghcr.nju.edu.cn/bjk110/vllm-spark:unholy-fusion-prod-ready ，再 docker tag ghcr.nju.edu.cn/bjk110/vllm-spark:unholy-fusion-prod-ready ghcr.io/bjk110/vllm-spark:unholy-fusion-prod-ready 更名。

---

### 步骤 7：预热模型缓存（两台各一次）

**做什么 + 为什么**：把 DeepSeek-V4-Flash-0731 的权重下载到本地 HuggingFace 缓存，避免启动时两台同时抢带宽、也便于校验完整性。**两台都要下载**（TP=2 时每台都要加载权重）。

```bash
# 在 DGX Spark 上（head 与 worker 均执行）
./prepare-dspark-model-cache.sh
```

✅ 预期输出：脚本下载并校验 `deepseek-ai/DeepSeek-V4-Flash-0731`（及所需 draft 模型）到 `HF_CACHE`，末尾提示缓存就绪。

> ⚠️ 注意：仓库明确指出容器内进程以 **uid 1000** 运行，HF 缓存目录必须对该 uid 可写，否则启动即报权限错。先一次性改好属主：
> ```bash
> # 在 DGX Spark 上（head 与 worker 均执行，把路径换成你的 HF_CACHE）
> sudo chown -R 1000:1000 <你的 HF_CACHE 目录>
> ```
> ℹ️ DeepSeek-V4-Flash-0731 在 HuggingFace 上可能为 **gated** 模型：若下载提示无权访问，需先在模型页接受条款并用 `huggingface-cli login` 登录。
>
> ℹ️ 官方 `0731` 权重还需应用仓库的 **Patch 4**（以 bind-mount 方式生效），具体步骤见仓库 *"Updating to the official 0731 release"* 小节——本章不复制其细节，照该小节操作即可。


**如已下载好模型**
在 `.env.dspark` 中设置模型路径：

```
DSPARK_MODEL=/绝对路径/DeepSeek-V4-Flash-0731
```

并修改 docker-compose.dspark.yml： 

```
volumes:
      # 添加下面这行：把宿主机的模型路径映射到容器内相同的路径
      - ${DSPARK_MODEL}:${DSPARK_MODEL}
```


---

### 步骤 8：启动（worker-first）

**做什么 + 为什么**：多机 vLLM 要求 **worker 先就位、head 再连**。`start` 脚本已把这套时序处理好：它先在 worker 上拉起 rank 1 进程，再在 head 上启动主进程并经 `mp` 后端连过去。

```bash
# 在 DGX Spark 上（仅 head）
./start-deepseek-v4-flash-dspark.sh
```

✅ 预期输出：容器启动，日志里依次出现 worker 就绪、head 建连、模型加载、KV cache 分配等行。服务就绪后监听 `0.0.0.0:8888`。

启动时 vLLM 的关键参数（**引自仓库的 1M 上下文 profile**，了解含义即可，无需手改——由脚本/compose 注入）：

| 参数 | 值 | 含义 |
|------|-----|------|
| `--tensor-parallel-size` | `2` | 张量并行度 = 两台 GPU |
| `--distributed-executor-backend` | `mp` | 多机后端用 multiprocessing |
| `--nnodes` | `2` | 两个节点 |
| `--kv-cache-dtype` | `nvfp4_ds_mla` | NVFP4 压缩 KV 缓存（实验性） |
| `--block-size` | `256` | KV cache 块大小 |
| `--max-model-len` | `1048576` | 1M 上下文 |
| `--max-num-seqs` | `6` | 该 profile 下的并发序列数 |
| `--max-num-batched-tokens` | `8192` | 单批最大 token |
| `--gpu-memory-utilization` | `0.80` | 显存占用上限 |
| `--enable-prefix-caching` | — | 前缀缓存，长上下文命中更快 |
| `--async-scheduling` / `--enable-chunked-prefill` | — | 调度与分块预填优化 |
| `--speculative-config` | `{"method":"dspark","num_speculative_tokens":5,"draft_sample_method":"probabilistic"}` | DSpark 投机解码（每步猜 5 个） |

> TODO（待核实：仓库 README）：以上为仓库当前 1M profile 取值；`MTP_NUM_TOKENS`、`max-num-seqs` 等会随仓库迭代与所选 profile 变化，启动前以仓库说明为准。另：仓库强调环境变量 `VLLM_USE_B12X_MOE=1` 必须启用，否则 MoE 路径会静默回退、速度明显下降——该变量已在 compose 中默认设置。

> ⚠️ 注意：启动过程中会出现连续报错：
> curl: (7) Failed to connect to 127.0.0.1 port 8888 after 0 ms: Couldn't connect to server
> 它的意思是：启动脚本在等待 vLLM 服务启动并监听 8888 端口，但服务并没有按时启动成功。因为服务启动时间较长，报错会一直出现，需耐心等待。
> 可运行：docker logs --tail 200 deepseek-v4-flash-0731-dspark-1m-nvfp4-kv-2x-dgx-spark-vllm-dspark-1 查看服务器启动情况和是否有报错。

---

### 步骤 9：验证服务

**做什么 + 为什么**：分别从「API 可达」「KV cache 真的撑到 1M」「能正常生成」三个层面确认部署成功。

**9.1 查询模型列表**（API 可达性）：

```bash
# 在 DGX Spark 上（仅 head，或在能访问 head:8888 的机器上）
curl -fsS http://127.0.0.1:8888/v1/models
```

✅ 预期输出（JSON，含 DeepSeek-V4-Flash-0731 条目）：

```json
{
  "object": "list",
  "data": [
    { "id": "deepseek-ai/DeepSeek-V4-Flash-0731", "object": "model", ... }
  ]
}
```

**9.2 看启动日志里的 KV cache 与并发上限**（确认 1M 上下文就绪）：

```bash
# 在 DGX Spark 上（仅 head）
docker compose --env-file .env.dspark -f docker-compose.dspark.yml logs vllm-dspark | grep -E "GPU KV cache size|Maximum concurrency"
```

✅ 预期输出（**数值引自仓库实测，你的结果会因显存/profile 不同而异**）：

```
GPU KV cache size: 1,990,142 tokens      # 或 3,225,280 tokens 等
Maximum concurrency for 1,048,576 tokens per request: 1.90x
```

看到 KV cache 容量在百万量级、并发倍率 > 1，说明 1M 上下文 + 多并发确已生效。

**9.3 发一条聊天请求**（端到端生成）：

```bash
# 在你的笔记本上（经 head 的 fabric/管理网访问 head:8888）
curl http://<HEAD_NODE_IP>:8888/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "deepseek-ai/DeepSeek-V4-Flash-0731",
  "messages": [{"role": "user", "content": "用一句话介绍 DGX Spark。"}]
}'
```

✅ 预期输出：返回 OpenAI 兼容的 JSON，`choices[0].message.content` 是模型的中文回答。

> ℹ️ 关于性能：仓库实测吞吐约 **78–84 tok/s 峰值**（随 checkpoint 与 profile 而变），典型均值 ~55–68 tok/s。**前几次请求会偏慢**（cudagraph 捕获与缓存预热），压测前请先用若干请求「热身」。完整 benchmark 与各 profile 对比见仓库 README，本章不展开。

---

## 验证

整体部署成功的判定：**步骤 9.1 的 `/v1/models` 返回 DeepSeek-V4-Flash-0731，且步骤 9.2 日志显示百万级 KV cache 与并发倍率 > 1**。两者同时满足，即说明两台 Spark 的 TP=2 集群、1M 上下文 NVFP4 KV 缓存、DSpark 投机解码均已就绪。

---

## 下一步

- 想要更好的对话体验：把 API 接到 [42 Open WebUI](../../40-hands-on-projects/42-open-webui/README.md)，把 `OpenAI API Base` 指向 `http://<HEAD_NODE_IP>:8888/v1` 即可。
- 想压榨吞吐：参考仓库 README 的 **benchmark / 并发与上下文 profile** 小节，按你的负载（长文本 vs 高并发）调整 `MAX_NUM_SEQS`、`MTP_NUM_TOKENS`、`gpu-memory-utilization` 等。
- 交换机 fabric 方案、Patch 细节、preview checkpoint、去审查版变体等，均见[原仓库](https://github.com/tonyd2wild/DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark)，本章不再展开。
- 待「47 多机互联」「43 vLLM 高性能推理」先修章节完成后，会在前置条件处补上对应链接。

---

> ℹ️ 本版按需求**暂未编写「故障排查表」与每步的 ⚠️ 如果报错 表**，后续补充。常见坑（HF 缓存 uid 1000 权限、`VLLM_USE_B12X_MOE` 必开、冷启动需预热、`NCCL_SOCKET_IFNAME` 须填步骤 1 的 fabric 接口等）已就近写在对应步骤里。
