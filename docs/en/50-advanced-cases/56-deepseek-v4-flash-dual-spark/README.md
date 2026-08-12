**English** | [中文](../../../zh/50-advanced-cases/56-deepseek-v4-flash-dual-spark/README.md)
> Translation status: ✅ synced with zh

# 56 Dual-Spark Deployment of DeepSeek-V4-Flash-0731 (2× DGX Spark, TP=2)

> Difficulty: ⭐⭐⭐ Advanced
> Estimated time: 90–150 minutes (mostly image build + model download)
> What you'll learn: Turn two DGX Sparks into a TP=2 cluster and deploy DeepSeek-V4-Flash-0731 with vLLM + DSpark speculative decoding + 1M-context NVFP4 KV cache
> Prerequisites: Complete [41 First LLM Inference](../../40-hands-on-projects/41-ollama-inference/README.md); both DGX Sparks have finished [10 Power-On Setup](../../10-power-on-setup/README.md) and [20 Software Install](../../20-software-install/README.md), and can reach each other over the fabric (see Steps 1–2).
> 🌐 Third-party community source (deployment recipe): https://github.com/tonyd2wild/DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark
> 🌐 Official source (dual-node NCCL): https://build.nvidia.com/spark/nccl/stacked-sparks
> 🌐 Official source (CX-7 network config): https://developer.nvidia.cn/build-spark/multi-sparks-through-switch
>
> ℹ️ The **deployment recipe** in this chapter comes from the **community repo** above (not an NVIDIA official solution); the **dual-node NCCL** part follows NVIDIA's official stacked-sparks guide. The recipe is self-contained: deploy = `git clone` it + edit one `.env` + run 3 scripts. This chapter does not copy its scripts — it walks you through what each step does.

---

## Scenario

A single DGX Spark has 128 GB of unified memory and handles ten-billion-parameter inference just fine (see [Case 41](../../40-hands-on-projects/41-ollama-inference/README.md)). But when you want three things at once — **full DeepSeek-V4-Flash weights + a 1M (million-level) long context + multiple concurrent requests** — a single node's VRAM/memory gets tight.

The community recipe's answer is to build a **two-node tensor-parallel (TP=2) cluster** and stack three techniques to bring the per-node budget down:

- **NVFP4 KV cache** (`nvfp4_ds_mla`): compress the attention KV cache to 4-bit float, greatly extending the supportable context length;
- **DSpark speculative decoding**: a lightweight draft model "guesses" several tokens that the main model verifies in a batch, raising tokens generated per second;
- **vLLM multi-node (mp backend, 2 nodes)**: split the model tensors across both GPUs for cooperative inference.

Once it works you get an OpenAI-compatible API (`http://<head>:8888/v1`) that you can front with [42 Open WebUI](../../40-hands-on-projects/42-open-webui/README.md) and similar.

> ℹ️ The **direct connection** here uses the topology validated by NVIDIA's official stacked-sparks guide: the two CX-7 ports are linked **directly with a QSFP cable** (a single cable already saturates one port). Steps 1–2 are organized around this; the recipe's built-in NCCL parameters are tuned for a switch environment, and Step 5 explains how to adapt them to your direct-connect interface.

---

## Architecture

```
   ┌───────────────┐
   │  Your laptop   │  curl / browser / Open WebUI
   │  (client)     │
   └───────┬───────┘
           │  HTTP  OpenAI-compatible API
           ▼
   ┌─────────────────────────────────┐
   │   Head node (DGX Spark #1)       │
   │   · vLLM main process · rank 0   │
   │   · External API  0.0.0.0:8888   │
   │   · MASTER_ADDR = head fabric IP │
   └────────────────┬────────────────┘
                    │  CX-7 200G direct fabric (RoCE, over NCCL)
                    │  private subnet e.g. 192.168.100.0/24   MASTER_PORT=25440
                    ▼
   ┌─────────────────────────────────┐
   │   Worker node (DGX Spark #2)     │
   │   · vLLM rank 1 (worker starts first) │
   └─────────────────────────────────┘
```

- **Primary path (this case)**: the two CX-7 ports are linked **directly with a QSFP cable** (NVIDIA's official stacked-sparks approach — a single line saturates one port at 200G; two cables need all four RoCE interfaces addressed to reach full aggregate bandwidth), on a small private subnet.
- **Fallback path**: if you already have a switch, you can instead use the **switched fabric** the reference repo tested (MikroTik CRS812, same subnet); the configuration idea is identical.

---

## Step-by-Step

> Convention: pick one Spark as **head** (runs the vLLM main process and exposes the `:8888` API), the other as **worker**. Commands below note where they run.

### Step 1: Physical Direct Connection & NIC Identification

**What & why**: The two TP=2 GPUs exchange intermediate tensors over a high-speed fabric, so traffic must go through DGX Spark's built-in **ConnectX-7 (200 Gbps)** NIC, not the 10 GbE management port. The CX-7 ports ship in **RoCE** (RDMA over Converged Ethernet) mode — this matters, because it determines how the NCCL parameters below should be filled in. First, link the two CX-7 ports **directly with a QSFP cable** (the official stacked-sparks guide confirms a single QSFP cable saturates one port at 200G; two cables need all four RoCE interfaces addressed for full aggregate bandwidth).

Once cabled, identify the CX-7 device and its interface name on each node:

```bash
# On the DGX Spark (head and worker)
# 1) Confirm ConnectX-7 is present
lspci | grep -i mellanox

# 2) Key: use ibdev2netdev to see the RoCE port → network interface mapping and confirm the port is Up
ibdev2netdev
```

✅ Expected output (illustrative — **your interface names depend on your hardware**; note the `roce` device-name prefix, which means RoCE rather than IB mode):

```
rocep1s0f0 port 1 ==> enp1s0f0np0 (Up)       ← the one used for the direct link; Up means the link is up
rocep1s0f1 port 1 ==> enp1s0f1np1 (Down)
roceP2p1s0f0 port 1 ==> enP2p1s0f0np0 (Up)
roceP2p1s0f1 port 1 ==> enP2p1s0f1np1 (Down)
```

Note the interface names that are **Up** on both nodes (e.g. `enp1s0f0np0` and `enP2p1s0f0np0` — both must be configured), and confirm the link negotiated 200G:

```bash
# On the DGX Spark (head and worker)
sudo ethtool <FABRIC_IF> | grep Speed
```

✅ Expected output: `Speed: 200000Mb/s`.

There are two ways to assign persistent IPs to the fabric interfaces, matching the official guide's Step 5 **4.1 script** and **4.2 manual IP addressing** — pick one.

> ℹ️ The examples below use the official guide's `192.168.100.0/24` subnet: head = `192.168.100.10`, worker = `192.168.100.12` (the first port of official Node 1 / Node 2). You can pick any subnet as long as both nodes are on the same one.

#### Method A: Cluster network configuration script (official 4.1)

The official `spark_cluster_setup` script does it all in one pass: assigns fabric IPs to each Spark, sets up passwordless SSH between nodes, validates multi-node connectivity, and runs an NCCL bandwidth test. **Using the script lets you skip Method B and the passwordless-SSH setup in Step 3** (the script already covers it).

```bash
# On the DGX Spark (head only)
git clone https://github.com/NVIDIA/dgx-spark-playbooks.git
cd dgx-spark-playbooks/nvidia/multi-sparks-through-switch/assets/spark_cluster_setup
# Follow that directory's README.md; typical usage (exact params per the README):
./spark_cluster_setup --run-setup
```

✅ Expected output: the script completes IP config, SSH mutual trust, connectivity checks, and the NCCL `all_gather` bandwidth test, then prints a summary.

> ℹ️ This script is designed for a "switch + multi-node" cluster; for a two-node direct connection its **network configuration and validation parts still apply** — only the physical topology differs. Node count, IPs, roles, and other parameters follow the script directory's README.

#### Method B: Manual IP addressing (official 4.2, "3. Manual IP addressing")

Without the script, write netplan by hand. The file is `/etc/netplan/40-cx7.yaml`; with a direct link there is no DHCP, so use manual assignment.

On **head**:

```bash
# On the DGX Spark (head only)
sudo tee /etc/netplan/40-cx7.yaml > /dev/null <<EOF
network:
  version: 2
  ethernets:
    enp1s0f0np0:           # the (Up) interface in the example; use your ibdev2netdev output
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

On **worker** (change the IP to `.12`):

```bash
# On the DGX Spark (worker only)
sudo tee /etc/netplan/40-cx7.yaml > /dev/null <<EOF
network:
  version: 2
  ethernets:
    enp1s0f0np0:
      addresses:
        - 192.168.100.12/24
      dhcp4: no
      mtu: 9000  # Jumbo frames improve throughput; with a switch you can set 9216
    enP2p1s0f0np0:
      addresses:
        - 192.168.100.13/24
      dhcp4: no
      mtu: 9000
EOF
sudo chmod 600 /etc/netplan/40-cx7.yaml
sudo netplan apply
```

| Role | fabric interface | fabric IP | Purpose |
|------|-------------|-----------|------|
| head | `<FABRIC_IF>` | `192.168.100.10` | Also `MASTER_ADDR` and the API host |
| worker | `<FABRIC_IF>` | `192.168.100.12` | After worker-first startup, waits for head to connect |


Verify the IPs took effect and test connectivity (do this for both methods):

```bash
# On the DGX Spark (head and worker) — confirm the IP is assigned
ip addr show <FABRIC_IF> | grep -w inet

# On the DGX Spark (head only) — ping the peer
ping -c 3 192.168.100.12
```

✅ Expected output: `ip addr` shows `192.168.100.x/24`; `ping` shows `0% packet loss`.

> ⚠️ Note: Make sure you are configuring the CX-7 fabric port rather than the management port, so you don't lock yourself out of SSH. If you are on a switch with DHCP, you can replace `manual` with `dhcp4: true` (or Link-Local). Full multi-node configuration, DHCP/Link-Local options, and rollback (`sudo rm /etc/netplan/40-cx7.yaml && sudo netplan apply`) are in NVIDIA's official [multi-sparks-through-switch](https://developer.nvidia.cn/build-spark/multi-sparks-through-switch) Step 5 — **its base network configuration applies to direct connect too**; only the physical topology changes from "each node to a switch" to "two nodes back-to-back".

> The GB10 chip cannot provide a single device with more than x4 of PCIe lane width. To reach 200 Gbps, ConnectX-7 therefore enables **Socket Direct** mode, aggregating two independent PCIe x4 links to jointly deliver 200 Gbps of bandwidth. In Socket Direct mode the ConnectX-7 NIC is driven by two independent PCIe x4 links on the GB10 SoC (call them path A and path B), so each physical port is enumerated as two PCIe devices — i.e. two logical interfaces. A single PCIe x4 link carries only 100 Gbps, which cannot meet the 200 Gbps requirement; to achieve the full 200 Gbps when configuring the network and shaping traffic you must use both links (path A and path B) simultaneously — even with only one physical port, make sure both paths carry traffic.
![](assets/01-logicport.jpg)

---

### Step 2: NCCL Fabric Connectivity Check (Direct)

**What & why**: Before running the long, heavy DeepSeek deployment, run a lightweight NCCL `all_gather` test to confirm the 200G fabric between the two GPUs actually works and hits the expected bandwidth. This step uses scripts from NVIDIA's official stacked-sparks guide: they compile NCCL (v2.30.7-1, matching Blackwell `sm_121`) and the test suite on both nodes, then run `all_gather_perf` once.

Download the official helper scripts (on head):

```bash
# On the DGX Spark (head only)
curl -fsSL https://raw.githubusercontent.com/NVIDIA/dgx-spark-playbooks/refs/heads/main/nvidia/nccl/assets/setup.sh -o setup.sh
curl -fsSL https://raw.githubusercontent.com/NVIDIA/dgx-spark-playbooks/refs/heads/main/nvidia/nccl/assets/launch.sh -o launch.sh
```

Compile NCCL and the test suite on both nodes (the script also compiles on the worker over SSH):

```bash
# On the DGX Spark (head only)
# The argument is the worker IP reachable from head over SSH (the official example uses the management IP)
bash setup.sh <WORKER_SSH_IP>
```

Run the `all_gather` test with the direct topology:

```bash
# On the DGX Spark (head only)
bash launch.sh --topology direct <HEAD_SSH_IP> <WORKER_SSH_IP>
```

✅ Expected output: `all_gather_perf` finishes with no errors, and the aggregate bandwidth (`algbw`) at each size is close to the 200 Gbps line rate. Seeing that means the NCCL/RoCE link between the two nodes is usable.

> ℹ️ To push all the way to 200G, you can run a large-buffer test manually — go into `~/nccl-tests/build/` and run `./all_gather_perf -b 16G -e 16G -f 2` (arguments from the official guide). The `NCCL_SOCKET_IFNAME` set by the script points at the shared control interface; data rides the RoCE HCA; see the official guide for the full `mpirun` parameters.
>
> ⚠️ Note: This step is only a "health check"; the `~/nccl/` and `~/nccl-tests/` it builds are independent and **do not** affect the NCCL bundled in the DeepSeek image later. Once it passes, move on to Step 3; if you don't need them, clean up with `rm -rf ~/nccl/ ~/nccl-tests/`.

---

### Step 3: Prepare the Runtime Environment on Each Node

**What & why**: Both nodes need Docker + the NVIDIA container runtime ([20 Software Install](../../20-software-install/README.md) should already cover this), with the GPU accessible to containers; head also needs passwordless SSH to worker (at launch, head pulls up the worker process over SSH — the *Connect two Sparks* playbook referenced in Step 1 also covers passwordless SSH).

```bash
# On the DGX Spark (head and worker)
# 1) Confirm the GPU is visible
nvidia-smi

# 2) Confirm Docker and the NVIDIA runtime are available
docker info | grep -i runtime
```

✅ Expected output: `nvidia-smi` lists the GPU; the runtime line of `docker info` shows `nvidia`.

Set up passwordless SSH from head to worker (if not done yet):

```bash
# On the DGX Spark (head only)
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519      # skip if you already have one
ssh-copy-id <username>@<WORKER_SSH_IP>                # push the public key to worker; WORKER_SSH_IP is the 200G network IP
ssh <username>@<WORKER_SSH_IP> 'echo ok && hostname'  # verify passwordless login
```

✅ Expected output: prints `ok` and the worker hostname directly, **without asking for a password**.

> ⚠️ Note: The runtime container needs elevated privileges such as `network_mode: host`, `ipc: host`, `shm_size: 64gb`, and mounting `/dev/infiniband` (built into the repo's compose). These settings loosen container isolation — only use them on two trusted intranet machines.

---

### Step 4: Clone the Recipe Repo (Both Nodes)

**What & why**: The deploy scripts and compose files live in the community recipe repo; both nodes need a copy (the scripts run locally on each machine).

```bash
# On the DGX Spark (head and worker)
git clone https://github.com/tonyd2wild/DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark.git
cd DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark
```

✅ Expected output: clone completes normally and you enter the repo directory; `ls` shows `build-dspark-vllm-runtime.sh`, `prepare-dspark-model-cache.sh`, `start-deepseek-v4-flash-dspark.sh`, `.env.dspark.example`, and so on.

---

### Step 5: Configure `.env.dspark` (Mainly on Head)

**What & why**: The recipe uses a single `.env.dspark` to describe "who is head, who is worker, how the fabric runs, where the model cache lives". Copy it from the template and edit it for your environment.

```bash
# On the DGX Spark (head only — edit here first)
cp .env.dspark.example .env.dspark
```

Key fields to set for your hardware (**field names follow the repo template**):

| Field | Meaning | Direct-connect example |
|------|------|----------------|
| `WORKER_HOST` | worker fabric IP | `192.168.100.12` |
| `WORKER_SCRIPT_DIR` | absolute path of the repo dir on worker | leave empty to mirror head's `.../DeepSeek-...-2x-DGX-Spark` |
| `MASTER_ADDR` | head fabric IP (NCCL rendezvous address) | `192.168.100.10` |
| `NCCL_SOCKET_IFNAME` | shared fabric control interface on both nodes | the `<FABRIC_IF>` from Step 1 (e.g. `enp1s0f0np0`) |
| `NCCL_IB_HCA` | RoCE NIC name (optional; leave empty to let NCCL auto-select) | the device from `ibdev2netdev`/`ibstat`, e.g. `mlx5_0` |
| `NCCL_IB_GID_INDEX` | RoCE GID index (only needs aligning if you pin the HCA) | tune to your port (the repo uses `3`) |
| `HF_CACHE` / `WORKER_HF_CACHE` | HuggingFace cache dirs on the two nodes | a writable path of your choice |
| `VLLM_HOST_IP` / `WORKER_VLLM_HOST_IP` | IP for vLLM comms on the **head / worker** | same as the fabric IP |
| `NODE_RANK` | unique node index | head is 0; set per worker as needed |
| `HEADLESS` | | leave empty on head, set to 1 on worker |

Serving-side defaults (**from the repo**; usually no need to change — just understand them):

| Default | Value | Meaning |
|--------|-----|------|
| `VLLM_HOST` | `0.0.0.0` | API listens on all interfaces |
| `MAX_MODEL_LEN` | `1048576` | max supported context = 1M tokens |
| `MAX_NUM_SEQS` | `12` | max concurrent sequences (varies by profile) |
| `GPU_MEMORY_UTILIZATION` | `0.85` | VRAM usage cap |
| `MTP_NUM_TOKENS` | `3` (`5` in newer benchmarks) | tokens DSpark speculatively generates per step |

> ℹ️ On NCCL parameters: the official guide in Step 2 uses a management interface for the control plane and the RoCE HCA for the data plane. Here, set `NCCL_SOCKET_IFNAME` to the fabric interface `<FABRIC_IF>` you found in Step 1 (both nodes must use the same name), and leave the data plane to the RoCE HCA that NCCL auto-discovers. The repo template's `eth0` / `mlx5_0` / `3` are for its switch environment — **copying them verbatim is likely wrong**; set them per your `ibdev2netdev` output.
>
> ℹ️ After editing, **copy this same `.env.dspark` to worker's** repo directory (the path matching `WORKER_SCRIPT_DIR`). The `.env.dspark` on both nodes must stay identical.

---

### Step 6: Build the vLLM + DSpark Runtime Image (Once per Node)

**What & why**: The recipe uses a multi-stage Dockerfile to pack vLLM, the DSpark integration, the NVFP4 kernels, and so on into one runtime image. **Both nodes must build identical images**, otherwise the two ends' operators will mismatch at TP=2.

```bash
# On the DGX Spark (head and worker — build locally on each)
./build-dspark-vllm-runtime.sh
```

✅ Expected output: the script builds the base overlay and the Stage C NVFP4 image in turn and prints the image tag at the end. The build takes a while.

> ⚠️ Note: The build downloads the `ghcr.io/bjk110/vllm-spark:unholy-fusion-prod-ready` image, which is slow from within China. You can pre-pull it via the mirror `ghcr.nju.edu.cn/bjk110/vllm-spark:unholy-fusion-prod-ready`, then retag: `docker tag ghcr.nju.edu.cn/bjk110/vllm-spark:unholy-fusion-prod-ready ghcr.io/bjk110/vllm-spark:unholy-fusion-prod-ready`.

---

### Step 7: Pre-warm the Model Cache (Once per Node)

**What & why**: Download the DeepSeek-V4-Flash-0731 weights to the local HuggingFace cache, so the two nodes don't compete for bandwidth at startup and so integrity can be verified. **Both nodes must download** (each node loads the weights under TP=2).

```bash
# On the DGX Spark (head and worker)
./prepare-dspark-model-cache.sh
```

✅ Expected output: the script downloads and verifies `deepseek-ai/DeepSeek-V4-Flash-0731` (and the required draft model) into `HF_CACHE`, then reports the cache is ready.

> ⚠️ Note: The repo notes that the in-container process runs as **uid 1000**, and the HF cache directory must be writable by that uid or startup fails immediately with a permission error. Fix ownership once up front:
> ```bash
> # On the DGX Spark (head and worker — replace the path with your HF_CACHE)
> sudo chown -R 1000:1000 <your HF_CACHE directory>
> ```
> ℹ️ DeepSeek-V4-Flash-0731 may be a **gated** model on HuggingFace: if the download says access denied, first accept the terms on the model page and `huggingface-cli login`.
>
> ℹ️ The official `0731` weights also need the repo's **Patch 4** applied (via bind-mount); see the repo's *"Updating to the official 0731 release"* section for the exact steps — this chapter does not copy those details, just follow that section.


**If you have already downloaded the model**
Set the model path in `.env.dspark`:

```
DSPARK_MODEL=/absolute/path/DeepSeek-V4-Flash-0731
```

And edit `docker-compose.dspark.yml`:

```
volumes:
      # add this line: map the host model path to the same path inside the container
      - ${DSPARK_MODEL}:${DSPARK_MODEL}
```


---

### Step 8: Launch (Worker-First)

**What & why**: Multi-node vLLM requires the **worker to be up first, then head connects**. The `start` script handles this ordering: it brings up the rank-1 process on worker first, then starts the main process on head and connects to it over the `mp` backend.

```bash
# On the DGX Spark (head only)
./start-deepseek-v4-flash-dspark.sh
```

✅ Expected output: the container starts, and the log shows worker ready, head connecting, model loading, and KV-cache allocation in turn. Once ready it listens on `0.0.0.0:8888`.

Key vLLM launch parameters (**from the repo's 1M-context profile**; just understand them — no manual edits needed, they are injected by the script/compose):

| Parameter | Value | Meaning |
|------|-----|------|
| `--tensor-parallel-size` | `2` | tensor-parallel degree = two GPUs |
| `--distributed-executor-backend` | `mp` | multi-node backend uses multiprocessing |
| `--nnodes` | `2` | two nodes |
| `--kv-cache-dtype` | `nvfp4_ds_mla` | NVFP4-compressed KV cache (experimental) |
| `--block-size` | `256` | KV-cache block size |
| `--max-model-len` | `1048576` | 1M context |
| `--max-num-seqs` | `6` | concurrent sequences for this profile |
| `--max-num-batched-tokens` | `8192` | max tokens per batch |
| `--gpu-memory-utilization` | `0.80` | VRAM usage cap |
| `--enable-prefix-caching` | — | prefix cache; faster on long-context hits |
| `--async-scheduling` / `--enable-chunked-prefill` | — | scheduling and chunked-prefill optimizations |
| `--speculative-config` | `{"method":"dspark","num_speculative_tokens":5,"draft_sample_method":"probabilistic"}` | DSpark speculative decoding (5 guesses per step) |

> TODO (verify against the repo README): the above are the repo's current 1M-profile values; `MTP_NUM_TOKENS`, `max-num-seqs`, and others change as the repo iterates and with the chosen profile — confirm against the repo before launch. Also: the repo stresses that the environment variable `VLLM_USE_B12X_MOE=1` must be enabled, otherwise the MoE path silently falls back and speed drops noticeably — this variable is set by default in the compose.

> ⚠️ Note: During startup you will see repeated errors:
> `curl: (7) Failed to connect to 127.0.0.1 port 8888 after 0 ms: Couldn't connect to server`
> This means the launch script is waiting for the vLLM service to come up and listen on 8888, but it hasn't started on time. Because the service takes a while to start, these errors keep appearing — be patient.
> You can run: `docker logs --tail 200 deepseek-v4-flash-0731-dspark-1m-nvfp4-kv-2x-dgx-spark-vllm-dspark-1` to see server startup progress and any errors.

---

### Step 9: Verify the Service

**What & why**: Confirm the deployment from three angles: "the API is reachable", "the KV cache really reaches 1M", and "it can generate".

**9.1 Query the model list** (API reachability):

```bash
# On the DGX Spark (head only, or any machine that can reach head:8888)
curl -fsS http://127.0.0.1:8888/v1/models
```

✅ Expected output (JSON, with a DeepSeek-V4-Flash-0731 entry):

```json
{
  "object": "list",
  "data": [
    { "id": "deepseek-ai/DeepSeek-V4-Flash-0731", "object": "model", ... }
  ]
}
```

**9.2 Check the KV cache and concurrency cap in the startup log** (confirm 1M context is ready):

```bash
# On the DGX Spark (head only)
docker compose --env-file .env.dspark -f docker-compose.dspark.yml logs vllm-dspark | grep -E "GPU KV cache size|Maximum concurrency"
```

✅ Expected output (**values are from the repo's measured run; yours will vary with VRAM/profile**):

```
GPU KV cache size: 1,990,142 tokens      # or 3,225,280 tokens, etc.
Maximum concurrency for 1,048,576 tokens per request: 1.90x
```

Seeing a KV-cache capacity in the millions and a concurrency multiplier > 1 means 1M context + concurrency is actually in effect.

**9.3 Send a chat request** (end-to-end generation):

```bash
# On your laptop (reach head:8888 over the fabric/management network)
curl http://<HEAD_NODE_IP>:8888/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "deepseek-ai/DeepSeek-V4-Flash-0731",
  "messages": [{"role": "user", "content": "Introduce DGX Spark in one sentence."}]
}'
```

✅ Expected output: an OpenAI-compatible JSON whose `choices[0].message.content` is the model's reply.

> ℹ️ On performance: the repo measured about **78–84 tok/s peak** (varies with checkpoint and profile), with a typical mean of ~55–68 tok/s. **The first few requests are slower** (cudagraph capture and cache warm-up) — warm up with a few requests before benchmarking. Full benchmarks and profile comparisons are in the repo README and are not expanded here.

---

## Verification

The deployment is successful when **Step 9.1's `/v1/models` returns DeepSeek-V4-Flash-0731, and Step 9.2's log shows a million-level KV cache with a concurrency multiplier > 1**. Both together mean the two Sparks' TP=2 cluster, the 1M-context NVFP4 KV cache, and DSpark speculative decoding are all ready.

---

## Next Step

- For a better chat experience: point the API at [42 Open WebUI](../../40-hands-on-projects/42-open-webui/README.md) and set `OpenAI API Base` to `http://<HEAD_NODE_IP>:8888/v1`.
- To squeeze throughput: see the repo README's **benchmark / concurrency & context profile** sections and tune `MAX_NUM_SEQS`, `MTP_NUM_TOKENS`, `gpu-memory-utilization`, etc. for your load (long context vs. high concurrency).
- The switched-fabric approach, patch details, preview checkpoint, uncensored variant, and more are all in the [original repo](https://github.com/tonyd2wild/DeepSeek-V4-Flash-0731-DSpark-1M-NVFP4-KV-2x-DGX-Spark); not expanded here.
- Once the planned "47 Multi-Spark networking" and "43 vLLM high-performance inference" prerequisites are written, the matching links will be added to the prerequisites line.

---

> ℹ️ Per the original request, this version **does not yet include a "Troubleshooting Table" or per-step ⚠️ "If it errors" tables** — to be added later. The common pitfalls (HF cache uid-1000 permissions, `VLLM_USE_B12X_MOE` must be on, cold-start warm-up, `NCCL_SOCKET_IFNAME` must be the Step-1 fabric interface, etc.) are noted inline in the relevant steps.
