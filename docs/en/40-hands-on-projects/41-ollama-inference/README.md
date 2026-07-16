**English** | [中文](../../../zh/40-hands-on-projects/41-ollama-inference/README.md)
> Translation status: ✅ synced with zh

# 41 First LLM Inference: Run a Large Model on Spark with Ollama

> Difficulty: ⭐ Beginner
> Estimated time: 20 minutes
> What you'll learn: Install Ollama on DGX Spark, pull a model, and call the API for inference
> Prerequisites: Complete [10 Power-On Setup](../../10-power-on-setup/README.md) and [20 Software Install](../../20-software-install/README.md)
> 🌐 Official English source: https://github.com/NVIDIA/dgx-spark-playbooks/blob/master/nvidia/ollama/README.md

---

## Scenario

This is your first AI task on the DGX Spark. Getting Ollama inference running proves the device's GPU can properly accelerate a large language model — every hands-on case that follows is built on the foundation of "the GPU can run inference."

---

## Step-by-Step

### Step 1: Check Whether Ollama Is Already Installed

First, see whether Ollama is already installed on the system, to avoid reinstalling.

```bash
# On the DGX Spark
ollama --version
```

✅ Expected output (when already installed):

```
ollama version is 0.5.7
```

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| `ollama: command not found` | Ollama isn't installed yet | Normal — proceed to **Step 2** to install |
| `ollama: command not found` (you're sure it was installed) | The install path isn't on PATH | Run `source ~/.bashrc` or reopen the terminal |

---

### Step 2: Install Ollama

Use Ollama's official one-line install script. It automatically downloads the binary and registers a systemd service — no manual configuration needed.

```bash
# On the DGX Spark
curl -fsSL https://ollama.com/install.sh | sh
```

✅ Expected output (last few lines):

```
>>> Installing ollama to /usr/local/bin ...
>>> Creating ollama user ...
>>> Creating ollama systemd service ...
>>> Starting ollama service ...
>>> The Ollama API is now available at 127.0.0.1:11434
```

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| `curl: (7) Failed to connect to ollama.com` | Network unreachable or DNS issue | Check Spark's network: `ping 8.8.8.8`; for DNS try `ping ollama.com`; see → `../../90-faq/95-inference.md` |
| `Permission denied` | The current user can't write to `/usr/local/bin` | The script already includes `sudo` internally; if it still fails, run `sudo curl -fsSL https://ollama.com/install.sh | sudo sh` manually |

---

### Step 3: Pull a Model

Download the Qwen 2.5 32B model — recommended by the official playbook and optimized for Blackwell-architecture GPUs. The model file is about 18 GB; download time depends on your network speed.

```bash
# On the DGX Spark
ollama pull qwen2.5:32b
```

✅ Expected output (the progress bar during the pull):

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

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| `Error: pull failed: no space left on device` | Spark is out of storage | Run `df -h` to check disk usage, clean up unneeded files, then retry; or switch to a smaller model `ollama pull qwen2.5:7b`; see → `../../90-faq/95-inference.md` |
| `Error: model not found` | The model name is misspelled | Confirm the name: `ollama list` (to see downloaded models) or search the correct name in the [Ollama Library](https://ollama.com/library) |

---

### Step 4: Establish an SSH Tunnel via NVIDIA Sync

Ollama by default only listens on Spark's local `127.0.0.1:11434`, which your laptop can't reach directly. NVIDIA Sync's "Custom Apps" feature can build an SSH tunnel that maps Spark's port 11434 to your laptop's `localhost:11434` — no need to expose the port on the network.

**4.1 Open the NVIDIA Sync settings UI**

On your laptop, click the NVIDIA Sync icon in the system tray (bottom-right of the taskbar), then click the gear icon in the top-right to open the settings window, and switch to the **Custom** tab.

**4.2 Add a custom app**

Click the **Add New** button and fill in the config per the table below:

| Field | Value |
|------|--------|
| Name | `Ollama Server` |
| Port | `11434` |
| Auto open in browser | Uncheck (this is an API endpoint, not a web page) |
| Start Script | Leave empty |

When done, click **Add** to save.

**4.3 Start the tunnel**

Click the NVIDIA Sync tray icon again, find **Ollama Server** under the **Custom** section, and click it to activate the tunnel. When the status indicator shows connected, the tunnel is up.

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| No response after clicking / status stuck on "connecting" | NVIDIA Sync's connection to Spark is unstable | Check whether the Sync main UI shows Spark online; try restarting NVIDIA Sync; see → `../../90-faq/97-network-multinode.md` |
| "Port already in use" | Local port 11434 on the laptop is occupied | Close the program using that port (`lsof -i :11434` or `netstat -ano \| findstr 11434`), or change the Custom App's port to another value |


**👀 4.4 Bonus:**

You can also make Ollama listen on all network interfaces (`0.0.0.0`) by modifying the `OLLAMA_HOST` environment variable.

#### Method 1: Persist as a system service (recommended)

If your Ollama was installed via the official script, it usually runs as a systemd service in the background. We need to edit that service's configuration file.

```bash
# On the DGX Spark

# 1. Edit the ollama service config with systemctl
sudo systemctl edit ollama.service

```

This opens a text editor. **Type in** the following directly in the editor (if `[Service]` already exists, make sure not to duplicate it — just merge):

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"

```

> **💡 Tip:**
> * `0.0.0.0` allows any external IP to access Ollama on this machine.
> * `11434` is Ollama's default port; you can change it as needed.
>


Save and exit the editor (if it's nano, press `Ctrl + O` to save, then `Ctrl + X` to exit).

```bash
# 2. Reload the systemd config and restart the Ollama service
sudo systemctl daemon-reload
sudo systemctl restart ollama

```

#### Method 2: Temporary in the current terminal (for testing only)

If you run `ollama serve` directly from the command line rather than as a service, you can set the environment variable right in the terminal.

```bash
# Set the environment variable in the current session
export OLLAMA_HOST="0.0.0.0:11434"

# Start the service
ollama serve

```

---

### Step 5: Verify API Connectivity From Your Laptop

With the tunnel up, use curl on your laptop to call the Ollama API and send a chat request, verifying that the end-to-end inference path works.

```bash
# On your laptop
curl http://localhost:11434/api/chat -d '{
  "model": "qwen2.5:32b",
  "messages": [{
    "role": "user",
    "content": "Introduce DGX Spark in one sentence."
  }],
  "stream": false
}'
```

✅ Expected output (the inference result returned as JSON):

```json
{
  "model": "qwen2.5:32b",
  "created_at": "2025-10-20T12:30:45.123Z",
  "message": {
    "role": "assistant",
    "content": "DGX Spark is a compact AI supercomputer from NVIDIA powered by the GB10 Blackwell GPU, designed for local large-model inference and development."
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

Seeing `"done": true` and the reply text in `message.content` means the complete inference path from laptop to Spark is working.

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| `curl: (7) Failed to connect to localhost port 11434: Connection refused` | The SSH tunnel isn't active or has dropped | Go back to **Step 4.3** and confirm the Ollama Server tunnel shows connected in NVIDIA Sync; see → `../../90-faq/95-inference.md` |
| `{"error":"model 'qwen2.5:32b' not found"}` | The model wasn't pulled successfully or the name doesn't match | Back on Spark, run `ollama list` to confirm the model exists; re-run `ollama pull qwen2.5:32b` if needed |

---

## Verification

Run the following to list all downloaded models on Spark; confirming `qwen2.5:32b` appears is enough:

```bash
# On your laptop
curl http://localhost:11434/api/tags
```

✅ Expected output:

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

Seeing the model list means install, pull, tunnel, and API are all wired up end to end.

---

## Next Step

The inference API works, but chatting over curl isn't convenient. → [42 Open WebUI](../42-open-webui/README.md) shows you how to deploy a ChatGPT-like web chat interface with Docker, connect it to the Ollama backend, and get a much better conversational experience.

---

## Troubleshooting Table

| Symptom | Cause | Solution |
|------|------|------|
| Laptop `curl localhost:11434` returns Connection refused | The NVIDIA Sync tunnel isn't started | Activate the Ollama Server tunnel in Sync; see → `../../90-faq/95-inference.md` |
| `ollama pull` reports out of disk space | Spark is low on storage | `df -h` to check the disk; free up space or switch to a smaller model (e.g. `qwen2.5:7b`) |
| After install, `ollama: command not found` | The install path isn't on PATH | Reopen the terminal, or run `source ~/.bashrc`; see → `../../90-faq/92-system-os.md` |
| API returns `model not found` | The model wasn't pulled or the name is wrong | Run `ollama list` on Spark to confirm the model name |
| Inference is very slow (under 10 tokens/sec) | The model is too large, overflows VRAM, and falls back to CPU | Run `nvidia-smi` to check GPU VRAM usage; switch to a smaller model or check whether another process filled the VRAM; see → `../../90-faq/98-performance.md` |
| Can't find a Custom tab in NVIDIA Sync | Sync version is too old | Upgrade NVIDIA Sync to the latest version; see → `../../90-faq/97-network-multinode.md` |
