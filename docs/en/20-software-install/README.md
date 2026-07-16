**English** | [中文](../../zh/20-software-install/README.md)
> Translation status: ✅ synced with zh

# 20 Basic Software Install

> Difficulty: ⭐ Beginner
> Estimated time: 40 minutes
> What you'll learn: The software environment preinstalled on Spark, and how to install commonly used software
> Prerequisites: Complete [10 Power-On Setup](../10-power-on-setup/README.md)
> 🌐 Official English source: https://docs.nvidia.com/dgx/dgx-spark/system-overview.html#software

> 🚧 This chapter is still being written.

## Scenario

Spark comes with a basic software environment preinstalled:
- **NVIDIA DGX OS**: an operating system optimized for AI workloads
- **Development tools**: CUDA, cuDNN, and NVIDIA's complete development ecosystem
- **Container support**: Docker and NVIDIA Container Runtime, for rapid deployment
- **NGC integration**: direct access to NVIDIA's container image registry (NVIDIA GPU Cloud)

You can also install the following software as needed:

- **uv**: an extremely fast Python package manager and project manager developed by Astral and written in Rust; a high-speed drop-in replacement for pip, pip-tools, and virtualenv.
- **nvm** (Node Version Manager): a Node.js version manager that lets you easily install, switch between, and manage multiple different Node.js versions on the same machine.
- **hf** (Hugging Face CLI): the official Hugging Face command-line tool for quickly downloading, uploading, and managing AI models and datasets, and interacting with the Hugging Face Hub from the terminal.
- **Miniconda**: a lightweight Anaconda distribution that includes only Conda core, Python, and a handful of essential packages — the standard tool for building isolated Python environments for scientific computing and engineering.
- **tmux**: a terminal multiplexer that lets you create, access, and control multiple development sessions within a single terminal window. Even if your laptop drops the SSH connection, tasks and scripts on the server keep running stably in the background.

## Step-by-Step

### Step 1: Install and Use uv

* **Install**: `curl -LsSf https://astral.sh/uv/install.sh | sh`

* **Verify**: `uv --version`
* **Expected output**:
```
uv x.y.z (built-in-date) # e.g. uv 0.6.0 (2025-02-15)
```

* **Common commands**:
  * Create a virtual environment: `uv venv`
  * Install dependencies at high speed: `uv pip install -r requirements.txt`



### Step 2: Install and Use nvm

* **Install**: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.5/install.sh | bash`

* **Verify**: `nvm --version`
* **Expected output**:
```
0.xx.x    # e.g. 0.40.1

```


* **Common commands**:
* Install and use a specific Node version: `nvm install 20 && nvm use 20`
* List installed versions: `nvm ls`



### Step 3: Install and Use hf (Hugging Face CLI)

* **Install**: `curl -LsSf https://hf.co/cli/install.sh | bash`
* **Verify**: `hf --help`
* **Expected output**: the terminal prints the tool's help documentation, usually beginning with:
```
Usage: hf [OPTIONS] COMMAND [ARGS]...

```

* **Common commands**:
* Log in to your account (requires a Token): `hf auth login`
* Download a model: `hf download <org>/<model>`

### Step 4: Install and Use Miniconda

* **Install**:
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh  # Note: choose the aarch64 version
bash Miniconda3-latest-XXX.sh

```

* **Verify**: `conda --version`
* **Expected output**:
```
conda 24.x.x # or a version number like conda 24.1.2

```

* **Common commands**:
  * Create a new isolated environment (specifying the Python version): `conda create -n myenv python=3.10`
  * Activate/switch to that environment: `conda activate myenv`
  * Exit the current environment: `conda deactivate`
  * List all created environments: `conda env list`

### Step 5: Install and Use tmux

* **Install**: `sudo apt update && sudo apt install tmux`
* **Verify**: `tmux -V` (note the capital V)
* **Expected output**:
```bash
tmux 3.x # or a version number like tmux 3.3a

```

* **Common commands**:
  * Create a new named session (recommended): `tmux new -s my_spark_job`
  * **Detach from the current session** (leave the task running in the background): press `Ctrl + B`, release, then press `D`.
  * List all background sessions currently running: `tmux ls`
  * **Reattach to (resume) a previous session**: `tmux a -t my_spark_job`
  * Kill/destroy a session entirely: `tmux kill-session -t my_spark_job`

## Next Step
→ [30 Environment Config](../30-environment-config/README.md)

## Troubleshooting Table

| Symptom | Cause | Solution |
|---|---|---|
| (TODO) | | |

For more issues see [90 FAQ](../90-faq/README.md).
