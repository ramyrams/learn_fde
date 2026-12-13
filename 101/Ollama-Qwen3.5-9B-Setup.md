# Local LLM Setup: Ollama + Qwen 3.5 9B (Windows)

Run the Qwen 3.5 9B model locally on a Windows laptop with an 8 GB NVIDIA GPU, and call it from PowerShell or any OpenAI-compatible SDK.

| Item | Value |
|---|---|
| Runtime | [Ollama](https://ollama.com) |
| Model | `qwen3.5:9b` (~6.6–7.6 GB) |
| Local endpoint | `http://localhost:11434` |
| OpenAI-compatible endpoint | `http://localhost:11434/v1` |
| Target hardware | 8 GB VRAM, 16 GB RAM |

---

## Contents

1. [Prerequisites](#1-prerequisites)
2. [Install Ollama](#2-install-ollama)
3. [Tune for an 8 GB GPU](#3-tune-for-an-8-gb-gpu)
4. [Download and run the model](#4-download-and-run-the-model)
5. [Chat controls](#5-chat-controls)
6. [Call the API from PowerShell](#6-call-the-api-from-powershell)
7. [Use from other projects](#7-use-from-other-projects)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Prerequisites

- Laptop plugged in to power (GPUs throttle on battery).
- **Armoury Crate → GPU Mode** set to **Standard** or **Ultimate** (not *Eco* or *Optimized*).
- **Armoury Crate → Operating Mode** set to **Performance** or **Turbo**.
- Latest NVIDIA driver installed. Verify the GPU is visible:

```powershell
nvidia-smi
```

---

## 2. Install Ollama

Run in PowerShell:

```powershell
irm https://ollama.com/install.ps1 | iex
```

> **What this does:** `irm` (`Invoke-RestMethod`) downloads the install script and `iex` (`Invoke-Expression`) runs it immediately.
> To review the script before running it:
>
> ```powershell
> irm https://ollama.com/install.ps1 -OutFile install.ps1
> notepad install.ps1
> .\install.ps1
> ```
>
> Alternatively, use the regular `.exe` installer from [ollama.com](https://ollama.com). Use one method, not both.

Verify the install:

```powershell
ollama --version
```

---

## 3. Tune for an 8 GB GPU

The 9B model takes 6.6–7.6 GB, leaving little room on the card for context. These settings help it stay fully on the GPU:

```powershell
setx OLLAMA_FLASH_ATTENTION 1
setx OLLAMA_KV_CACHE_TYPE q8_0
setx OLLAMA_CONTEXT_LENGTH 16384
```

| Setting | Purpose |
|---|---|
| `OLLAMA_FLASH_ATTENTION=1` | Faster attention, lower memory use |
| `OLLAMA_KV_CACHE_TYPE=q8_0` | Together with flash attention, roughly halves the memory context uses, with almost no quality loss |
| `OLLAMA_CONTEXT_LENGTH=16384` | 16K context is a safe start. The model supports 256K, but large contexts push work onto the CPU on an 8 GB card |

**Apply the settings:**

1. Quit Ollama from the system tray icon (right-click → **Quit Ollama**).
2. Start Ollama again from the Start menu.

> `setx` only affects **new** processes. Open a new PowerShell window afterwards as well.

---

## 4. Download and run the model

Make sure Ollama is running:

```powershell
irm http://localhost:11434
# Expected: Ollama is running
```

> If it isn't running, start the Ollama app from the Start menu, or run `ollama serve` in a separate terminal.

Download the model (~6.6 GB, one time):

```powershell
ollama pull qwen3.5:9b
```

Start an interactive chat:

```powershell
ollama run qwen3.5:9b --verbose
```

`--verbose` prints the **eval rate** (tokens/s) after each answer. Expect roughly 30–60 tokens/s on an 8 GB laptop GPU.

**Confirm it's running on the GPU.** In a second PowerShell window:

```powershell
ollama ps
```

The `PROCESSOR` column should show **100% GPU**. If it shows a CPU/GPU split, lower the context length (see [Troubleshooting](#8-troubleshooting)).

---

## 5. Chat controls

| Command / action | Effect |
|---|---|
| `/set nothink` | Turn off visible reasoning (faster replies for chat) |
| `/set think` | Turn reasoning back on (better for complex problems) |
| `describe this: C:\pics\diagram.png` | Send an image — the model accepts image input |
| `/bye` | Exit the chat |

The model unloads from the GPU after about 5 idle minutes.

---

## 6. Call the API from PowerShell

Paste into PowerShell and press **Enter** (twice if the prompt waits):

```powershell
$body = @{
  model    = "qwen3.5:9b"
  messages = @(@{ role = "user"; content = "Explain RAG in two sentences." })
} | ConvertTo-Json -Depth 5

$r = Invoke-RestMethod -Uri http://localhost:11434/v1/chat/completions `
       -Method Post -Body $body -ContentType "application/json"

$r.choices[0].message.content
```

The first call may take 10–30 seconds while the model loads onto the GPU.

Inspect the full response:

```powershell
$r | ConvertTo-Json -Depth 10   # full JSON, same shape as the OpenAI API
$r.usage                        # token counts: prompt, completion, total
```

### Optional: disable thinking via the native API

The native `/api/chat` endpoint supports Ollama-specific options such as `think`:

```powershell
$body = @{
  model    = "qwen3.5:9b"
  messages = @(@{ role = "user"; content = "Explain RAG in two sentences." })
  think    = $false
  stream   = $false
} | ConvertTo-Json -Depth 5

$r = Invoke-RestMethod -Uri http://localhost:11434/api/chat `
       -Method Post -Body $body -ContentType "application/json"

$r.message.content
```

| Endpoint | Use when |
|---|---|
| `/v1/...` | Connecting OpenAI-style SDKs and tools |
| `/api/...` | You need Ollama-specific controls (e.g. `think`) |

---

## 7. Use from other projects

### Authentication

The local API at `http://localhost:11434` **does not require authentication**. Projects on the same machine can call it directly.

Most OpenAI-style SDKs require an API key to start, so supply any placeholder string. The local server ignores it.

> **Note:** `OLLAMA_API_KEY` is for Ollama's **cloud** API (ollama.com), not the local server. Don't set it globally, or local calls may fail with 401/403 errors.

### Recommended pattern: `.env` configuration

Keep connection settings in each project's `.env` file. Switching between Ollama, Azure OpenAI or Microsoft Foundry then only changes configuration, not code.

```env
OPENAI_BASE_URL=http://localhost:11434/v1
OPENAI_API_KEY=ollama
MODEL=qwen3.5:9b
```

### Python example

```python
from openai import OpenAI

client = OpenAI()  # reads OPENAI_BASE_URL and OPENAI_API_KEY from the environment

r = client.chat.completions.create(
    model="qwen3.5:9b",
    messages=[{"role": "user", "content": "Explain RAG in two sentences."}],
)
print(r.choices[0].message.content)
```

The same approach works for C# / Semantic Kernel, LangChain, n8n and other OpenAI-compatible clients: set the base URL to `http://localhost:11434/v1` and use any string as the key.

### Network access

By default Ollama listens on `localhost` only. **Do not** set `OLLAMA_HOST=0.0.0.0` to expose it on the network without an authenticating gateway in front (e.g. LiteLLM Proxy), because anyone who can reach port 11434 can run and pull models.

---

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unable to connect to the remote server` | Ollama not running | Start Ollama from the Start menu |
| `model not found` | Model not downloaded or misspelled | `ollama pull qwen3.5:9b`, then check with `ollama list` |
| Very slow, CPU fans loud | Running on the CPU | Check Armoury Crate GPU mode, then `ollama ps` |
| `ollama ps` shows CPU/GPU split, or out-of-memory error | Context too large for VRAM | `setx OLLAMA_CONTEXT_LENGTH 8192`, then restart Ollama |
| Settings have no effect | Ollama not restarted after `setx` | Quit from the tray and start again |
| Script blocked by execution policy | PowerShell policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| First answer slow, later ones fast | Model loading into the GPU | Normal |
