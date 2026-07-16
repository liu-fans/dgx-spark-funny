**English** | [中文](../../../zh/40-hands-on-projects/42-open-webui/README.md)
> Translation status: ✅ synced with zh

# 42 WebUI Chat Interface: Add a GUI to Ollama with Open WebUI

> Difficulty: ⭐⭐ Intermediate
> Estimated time: 30 minutes
> What you'll learn: Run an Open WebUI container with Docker, connect it to the Ollama backend, and chat through a browser
> Prerequisites: Complete [41 Ollama Inference](../41-ollama-inference/README.md) (depends on the Ollama backend) and [30 Environment Config](../../30-environment-config/README.md) (Docker)
> 🌐 Official English source: https://github.com/NVIDIA/dgx-spark-playbooks/blob/master/nvidia/open-webui/README.md

---

## Scenario

Case 41 got the Ollama inference API running, but chatting via `curl` is a poor experience. This case deploys **Open WebUI** with Docker — a ChatGPT-like web chat interface — connected to your existing Ollama backend, so you (and your team) can run models on Spark right from the browser. This is also your first time running a service with Docker on Spark, laying the groundwork for later containerized cases.

---

## Step-by-Step

### Step 1: Confirm the Ollama Backend Is Running

Open WebUI is only the "front end"; model inference is still done by Ollama. First confirm that the Ollama service is healthy and has at least one model.

```bash
# On the DGX Spark
ollama list
```

✅ Expected output (lists downloaded models):

```
NAME            ID              SIZE      MODIFIED
qwen2.5:32b     58574f2e94b9    18 GB     2 hours ago
```

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| `ollama: command not found` | Ollama isn't installed yet | Complete [41 Ollama Inference](../41-ollama-inference/README.md) first |
| The list is empty | No model has been pulled | Go back to Case 41 and run `ollama pull qwen2.5:32b` |

---

### Step 2: Run the Open WebUI Container with Docker

Open WebUI ships an official Docker image. The command below starts the container in the background, maps the container's web port to Spark's port 3000, and lets the container reach the Ollama service on the host via `host.docker.internal`.

```bash
# On the DGX Spark
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

> 📝 Command breakdown (what each line means, for beginners):
> - `-d`: run the container in the background.
> - `-p 3000:8080`: map port 8080 inside the container to port 3000 on Spark.
> - `--add-host=host.docker.internal:host-gateway`: let the container reach the host (Spark itself) by this name.
> - `-e OLLAMA_BASE_URL=...`: tell Open WebUI where to find Ollama (the host's 11434).
> - `-v open-webui:/app/backend/data`: use a volume to persist chat history and accounts across restarts.
> - `--name open-webui`: give the container a memorable name for easy management.
> - `--restart always`: auto-start the container after Spark reboots.
> - The last line is the image name.

> ⚠️ **TODO (to verify)**: The official playbook may have Spark-specific parameters for GPU/network (such as mounting the GPU or adjusting ports). Before you proceed, check against the [🌐 official English source](https://github.com/NVIDIA/dgx-spark-playbooks/blob/master/nvidia/open-webui/README.md) to confirm parameters; this is a generic config.

✅ Expected output (returns a container ID):

```
a1b2c3d4e5f6...
```

Confirm the container is running:

```bash
# On the DGX Spark
docker ps --filter name=open-webui
```

✅ Expected output (the STATUS column reads `Up ...`, with port `0.0.0.0:3000->8080/tcp`):

```
CONTAINER ID   IMAGE                                ...   STATUS         PORTS                  NAMES
a1b2c3d4e5f6   ghcr.io/open-webui/open-webui:main   ...   Up 30 seconds  0.0.0.0:3000->8080/tcp open-webui
```

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| `docker: command not found` | Docker isn't installed or configured | Complete [30 Environment Config](../../30-environment-config/README.md); see → `../../90-faq/94-environment.md` |
| `docker: permission denied` | The current user isn't in the docker group | `sudo usermod -aG docker $USER`, then **log out and back in**; see → `../../90-faq/94-environment.md` |
| `port is already allocated` | Port 3000 is occupied | Use another port, e.g. `-p 3001:8080`; update the port in later steps accordingly |
| `image not found` / pull failed | Network/DNS issue | Check Spark's network; configure a Docker mirror if needed; see → `../../90-faq/94-environment.md` |

---

### Step 3: Build a Tunnel to the WebUI via NVIDIA Sync

Just like Case 41, Open WebUI runs on Spark and your laptop can't reach it by default. Use NVIDIA Sync to build an SSH tunnel that maps Spark's port 3000 to your laptop's localhost.

**3.1 Open NVIDIA Sync settings**

On your laptop, click the NVIDIA Sync tray icon → the gear icon (Settings) → the **Custom** tab.

**3.2 Add a custom app**

Click **Add New** and fill in per the table:

| Field | Value |
|------|--------|
| Name | `Open WebUI` |
| Port | `3000` |
| Auto open in browser | Check (this is a web page; you want it to open automatically) |
| Start Script | Leave empty |

After saving, click **Add**.

**3.3 Start the tunnel**

Click the NVIDIA Sync tray icon again and click **Open WebUI** under the **Custom** section to activate the tunnel. A connected status indicator means success.

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| No response after clicking | Sync's connection to Spark is unstable | Confirm Spark is online; restart NVIDIA Sync; see → `../../90-faq/97-network-multinode.md` |
| Browser opens but shows `Site can't be reached` | The container hasn't fully started | Wait about 30 seconds and refresh; or check readiness on Spark with `docker logs open-webui` |

---

### Step 4: First Registration and Login

With the tunnel up, the browser opens the Open WebUI page automatically (if it doesn't, visit `http://localhost:3000` manually).

**4.1 Register an admin account**

The first visit asks you to register — **the first account registered automatically becomes the admin**. Enter a username, email, and password (this is Open WebUI's own local account system, unrelated to NVIDIA).

**4.2 Log in**

Log in with the account you just registered to enter the main UI.

⚠️ If it errors:

| Error message | Cause | Quick fix |
|---------|------|---------|
| After registering, it says connecting to Ollama failed | The container can't reach Ollama | Go back to **Step 1** and confirm `ollama list` works; check that the `OLLAMA_BASE_URL` and `--add-host` in Step 2 are correct; see → `../../90-faq/94-environment.md` |

---

### Step 5: Pick a Model and Chat

**5.1 Start a new chat**

After logging in, click "New Chat" in the top-left or the "+" in the sidebar.

**5.2 Select a model**

Choose `qwen2.5:32b` from the top dropdown (the model pulled in Case 41). If you can't see the model, the Ollama connection has a problem — go back and check Steps 1 and 4.

**5.3 Send a message**

Type "Introduce DGX Spark in one sentence" in the input box and press Enter.

✅ Expected output: a streaming reply appears in the UI, and the bottom status bar shows the token generation speed. Smooth chatting means the WebUI ↔ Ollama ↔ GPU path is fully wired up.

---

## Verification

Confirm the whole path:
1. The browser can open `http://localhost:3000` and you can log in.
2. The top model dropdown shows `qwen2.5:32b`.
3. You can send a message and get a reply from the model.

If all three hold, this case is a success. You can check the container status on Spark at any time:

```bash
# On the DGX Spark
docker ps --filter name=open-webui
docker logs --tail 20 open-webui
```

---

## Next Step

You now have a working web chat interface. Next you can:
- → Go back to the [40 Hands-on Projects index](../README.md) and pick the next case (e.g. 43 vLLM high-performance inference).
- → Explore Open WebUI's advanced features: upload documents for RAG, multi-user management, API-key access, etc. (see the Open WebUI official docs).

---

## Troubleshooting Table

| Symptom | Cause | Solution |
|------|------|------|
| Browser can't open `localhost:3000` | NVIDIA Sync tunnel isn't started / container isn't up | Activate Open WebUI in Sync; on Spark run `docker ps` to see whether the container is `Up` |
| Container exits immediately (in `docker ps -a` STATUS is Exited) | Bad startup parameters or a port conflict | `docker logs open-webui` for the error; common causes are an occupied port or an incomplete image pull |
| The model dropdown is empty | Open WebUI didn't connect to Ollama | Confirm `OLLAMA_BASE_URL` and `--add-host` from Step 2; on Spark run `ollama list` to confirm a model exists |
| Replies are very slow or show GPU-related errors | The model isn't loaded onto the GPU | `nvidia-smi` to check GPU usage; confirm Ollama is using the GPU; see → `../../90-faq/98-performance.md` |
| WebUI loses data after a Spark reboot | No volume used | Confirm Step 2 included `-v open-webui:/app/backend/data`; this case's command already does |

> 📌 Want to completely uninstall Open WebUI? `docker rm -f open-webui && docker volume rm open-webui`.
