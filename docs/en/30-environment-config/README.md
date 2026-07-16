**English** | [中文](../../zh/30-environment-config/README.md)
> Translation status: ✅ synced with zh

# 30 Basic Environment Config

> Difficulty: ⭐⭐ Intermediate
> Estimated time: 40 minutes
> What you'll learn: NGC Docker images, SSH, Docker images, HF mirror
> Prerequisites: Complete [20 Software Install](../20-software-install/README.md)
> 🌐 Official English source: https://docs.nvidia.com/dgx/dgx-spark/index.html

> 🚧 This chapter is still being written.

## Scenario

Once your core software stack is ready, the next step is to bridge the connection between your laptop and the server, and to optimize the everyday development infrastructure. This section walks you through configuring an efficient daily development environment: seamless control of Spark from your laptop via passwordless SSH login, configuring the NVIDIA NGC container registry to pull official high-performance deep learning images, and configuring Docker and Hugging Face (HF) mirror sources for faster downloads in mainland-China network conditions. Once this is set up, you can drive Spark's compute power from your laptop as if it were a local machine.

## Step-by-Step

### Step 1: SSH Remote Access

To avoid typing a password on every connection, we'll set up SSH key-based login.

```bash
# On your laptop (Mac/Linux or Windows PowerShell)

# 1. Generate an SSH key pair (skip if you already have one; just press Enter through the prompts)
ssh-keygen -t ed25519 -C "your_email@example.com"

# 2. Copy your public key to the Spark server (replace username and spark-ip with your actual values)
ssh-copy-id username@spark-ip

# 3. Try logging in directly to verify
ssh username@spark-ip

```

* **✅ Expected output**:
You drop straight into Spark's terminal prompt, with no password prompt:
```text
Welcome to NVIDIA DGX Spark Version 7.2.3 (GNU/Linux 6.11.0-1014-nvidia aarch64)
username@spark:~$

```


* **⚠️ If it errors**:
* A `Permission denied` message or it still asks for a password: check that the permissions of `~/.ssh/authorized_keys` on the server are `600`.
* Other network or environment blocking issues → see [94 Environment](../90-faq/94-environment.md).

### Step 2: Configure Docker Permissions
To manage containers easily without using sudo, you must be in the docker group. If you choose to skip this step, you will need to run Docker commands with sudo.

Open a new terminal and test Docker access. In the terminal, run:

```Bash
docker ps
```

If you see a permission-denied error (e.g. permission denied while trying to connect to the Docker daemon socket), add your user to the docker group so you won't need to run commands with sudo.

```Bash

sudo usermod -aG docker $USER
newgrp docker
```

### Step 3: Configure the Docker NGC Registry

Most NVIDIA GPU-accelerated images are hosted on NVIDIA GPU Cloud (NGC); you must authenticate before pulling them.

```bash
# On the DGX Spark

# 1. Log in to nvcr.io (for the password, enter the API Key you applied for on NGC)
docker login nvcr.io
# Username: $oauthtoken
# Password: <your-NGC-API-KEY>

# 2. Test by pulling an official lightweight PyTorch image
docker pull nvcr.io/nvidia/pytorch:24.01-py3

```

* **✅ Expected output**:
```text
With $oauthtoken used correctly, the terminal shows:
Login Succeeded

Then it begins pulling the image:
24.01-py3: Pulling from nvidia/pytorch
Digest: sha256:abcd...
Status: Downloaded newer image for nvcr.io/nvidia/pytorch:24.01-py3

```


* **⚠️ If it errors**:
* `Unauthorized`: confirm that the username is **exactly** `$oauthtoken` (with the dollar sign) and that the API Key was copied correctly.
* `Network unreachable`: check the Spark server's connectivity to overseas networks.

### Step 4: Configure a Docker Registry Mirror

To speed up pulls of public non-NGC images (such as Ubuntu or Python base images you build on), it's recommended to configure an official mainland-China mirror.

```bash
# On the DGX Spark

# 1. Create or edit the Docker configuration file
sudo nano /etc/docker/daemon.json

# 2. Write the following config (adjust based on which mirrors are currently available; here using mainstream public-cloud accelerators as examples)
{
  "registry-mirrors": [
    "https://mirror.ccs.tencentyun.com",
    "https://hub-mirror.c.163.com"
  ]
  "features": {
    "containerd-snapshotter": true  # supports resumable pulls
  }
}

# 3. Restart the Docker service for the config to take effect
sudo systemctl daemon-reload
sudo systemctl restart docker

```

* **✅ Expected output**:
Run `docker info` and you'll see the configured mirrors toward the end of the output:
```text
Registry Mirrors:
 https://mirror.ccs.tencentyun.com/
 https://hub-mirror.c.163.com/

```

* **⚠️ If it errors**:
  * Docker service won't start: usually the JSON syntax in `daemon.json` is wrong (e.g. a missing comma or an unclosed brace). Use `sudo journalctl -u docker` to read the error log and fix it.


### Step 5: Configure an HF Mirror

When downloading LLM models or datasets from Hugging Face on Spark, connecting to the official source directly can be slow; it's recommended to configure the mainland-China `hf-mirror` mirror.

```bash
# On the DGX Spark

# 1. Set a temporary environment variable in the current terminal session to test
export HF_ENDPOINT="https://hf-mirror.com"

# 2. Use the huggingface-cli installed earlier to test-download a lightweight file (e.g. the config file)
hf download stabilityai/stable-diffusion-2-1 --include "config.json"

# 3. Once confirmed working, persist the variable in your environment
echo 'export HF_ENDPOINT="https://hf-mirror.com"' >> ~/.bashrc
source ~/.bashrc

```

* **✅ Expected output**:
The command line shows the file being resolved and downloaded successfully from `hf-mirror.com`:
```text
Downloading…: 100%|█████████████████████████████| 1.32k/1.32k [00:00<00:00, 4.12MB/s]
/home/username/.cache/huggingface/hub/models--stabilityai--stable-diffusion-2-1/.../config.json

```

* **⚠️ If it errors**:
  * `Connection error` or unable to resolve: confirm that `HF_ENDPOINT` is spelled correctly (mind the underscore) and has no trailing slash. If the mirror is under maintenance, try switching to another available proxy.

## Next Step
→ [40 Hands-on Projects](../40-hands-on-projects/README.md) (start with [41 Ollama](../40-hands-on-projects/41-ollama-inference/README.md))

## Troubleshooting Table

| Symptom | Cause | Solution |
|---|---|---|
| (TODO) | | |

For more issues see [90 FAQ](../90-faq/README.md).
