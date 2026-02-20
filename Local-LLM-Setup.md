# Local LLM Setup

archipilot can run with a **local LLM** instead of GitHub Copilot. This lets you use the full `@architect` experience in **air-gapped environments**, with **sensitive data**, or simply with your own hardware and models.

Under the hood, archipilot sends standard [OpenAI Chat Completions](https://platform.openai.com/docs/api-reference/chat) requests to any compatible server — no cloud dependency, no API keys.

---

## Supported Servers

| Server | Default endpoint | Notes |
|--------|-----------------|-------|
| [LM Studio](https://lmstudio.ai/) | `http://localhost:1234/v1` | GUI-based, easiest setup. macOS / Windows / Linux. |
| [GPT4All](https://gpt4all.io/) | `http://localhost:4891/v1` | GUI + CLI. Privacy-first, runs fully offline. |
| [Ollama](https://ollama.com/) | `http://localhost:11434/v1` | CLI. Lightweight, great for Docker & CI. `brew install ollama` |
| [llama.cpp](https://github.com/ggerganov/llama.cpp) | `http://localhost:8080/v1` | Minimal C++ server. `brew install llama.cpp` or build from source. |
| [LocalAI](https://localai.io/) | `http://localhost:8080/v1` | OpenAI drop-in replacement, Docker-first. |
| [vLLM](https://docs.vllm.ai/) | `http://localhost:8000/v1` | High-throughput serving (GPU recommended). |

Any server that exposes `/v1/chat/completions` with SSE streaming works.

---

## Quick Start

### 1. Install a local server

**LM Studio** (recommended for first-time users):
1. Download from [lmstudio.ai](https://lmstudio.ai/)
2. Launch and browse models → download one (see [Recommended Models](#recommended-models) below)
3. Go to **Local Server** tab → click **Start Server**

**Ollama** (recommended for CLI users):
```bash
brew install ollama          # macOS
ollama pull mistral:7b       # download a model
ollama serve                 # start the server (default: port 11434)
```

**GPT4All**:
1. Download from [gpt4all.io](https://gpt4all.io/)
2. Enable the **API Server** in Settings → check "Enable API Server"
3. Download a model from the model browser

### 2. Configure VS Code

Open **Settings** (`Cmd+,`) and set:

```json
{
  "archipilot.llm.provider": "local",
  "archipilot.llm.endpoint": "http://localhost:1234/v1",
  "archipilot.llm.model": "mistral-7b-instruct"
}
```

Or use the Settings UI: search for **archipilot llm**.

### 3. Use as normal

All `@architect` commands work exactly the same — the only difference is that AI calls go to your local server instead of GitHub Copilot.

```
@architect /analyze What is the impact of migrating to microservices?
@architect /status
@architect /c4
@architect /decide Should we adopt event-driven architecture?
```

---

## Configuration Reference

| Setting | Default | Description |
|---------|---------|-------------|
| `archipilot.llm.provider` | `"copilot"` | `copilot` (default) or `local` |
| `archipilot.llm.endpoint` | `"http://localhost:1234/v1"` | Base URL of the local server |
| `archipilot.llm.model` | `""` | Model name (empty = server default) |
| `archipilot.llm.temperature` | `0.2` | Sampling temperature (0 = deterministic, 2 = max creativity) |
| `archipilot.llm.maxTokens` | `4096` | Maximum tokens in the response |

### Endpoint URLs by server

| Server | Endpoint |
|--------|----------|
| LM Studio | `http://localhost:1234/v1` |
| GPT4All | `http://localhost:4891/v1` |
| Ollama | `http://localhost:11434/v1` |
| llama.cpp | `http://localhost:8080/v1` |
| LocalAI | `http://localhost:8080/v1` |
| vLLM | `http://localhost:8000/v1` |

---

## Recommended Models

For TOGAF architecture work, models need strong reasoning and structured output capabilities. Minimum recommendation: **7B parameters** with **8K context window**.

| Model | Size | Context | Good for |
|-------|------|---------|----------|
| **Mistral 7B Instruct** | 7B | 8K | Fast analysis, good reasoning |
| **Llama 3.1 8B Instruct** | 8B | 128K | Large vaults, long context |
| **Qwen 2.5 7B Instruct** | 7B | 32K | Strong structured output |
| **Mistral Small 22B** | 22B | 32K | Best quality for local use |
| **Llama 3.1 70B** (quantised) | 70B | 128K | Near-cloud quality (needs 48GB+ RAM) |
| **DeepSeek-Coder-V2-Lite** | 16B | 128K | Best for `/scan` (code-aware) |

> **Tip:** Use Q4_K_M or Q5_K_M GGUF quantisations for the best quality-to-speed ratio. Avoid Q2/Q3 for architecture analysis — the quality drop is significant.

---

## Switching Between Providers

You can switch at any time. When `archipilot.llm.provider` is `"copilot"`, all local settings are ignored. This makes it easy to toggle:

```json
// Use Copilot (default)
{ "archipilot.llm.provider": "copilot" }

// Switch to local
{ "archipilot.llm.provider": "local" }
```

You can also use **Workspace Settings** to configure per-project:
- Project A (sensitive client data) → `"local"`
- Project B (open-source) → `"copilot"`

---

## Troubleshooting

### "Local LLM request failed — is the server running?"

1. Check the server is running: `curl http://localhost:1234/v1/models`
2. Verify the port matches your `archipilot.llm.endpoint` setting
3. If using Ollama, ensure the model is loaded: `ollama list`

### Slow responses

- Use a smaller model (7B instead of 13B)
- Enable GPU acceleration in your server settings
- Reduce `archipilot.llm.maxTokens` (e.g. 2048)
- Use `archipilot.contextScoping: true` (default) to reduce input size

### Poor quality output

- Upgrade to a larger model (13B+ recommended for complex analysis)
- Try a different model family (Mistral and Qwen tend to work well for structured tasks)
- Lower the temperature to 0 for more deterministic output
- Ensure your model supports the context length your vault needs

### Empty or truncated responses

- Increase `archipilot.llm.maxTokens`
- Check server logs for OOM (out-of-memory) errors
- Try a quantised version of the same model

---

## Architecture

When `archipilot.llm.provider` is set to `"local"`, the extension:

1. Builds the same message array as Copilot mode (`User` / `Assistant` turns)
2. Converts messages to OpenAI Chat Completions format
3. Sends a **streaming** POST to `{endpoint}/chat/completions`
4. Parses Server-Sent Events (SSE) and streams text fragments to the chat panel
5. Cancellation tokens are honoured — stopping the chat aborts the HTTP request

The abstraction lives in `src/llm-provider.ts`. All 14 LLM call sites in `src/participant.ts` go through the `sendLlmRequest()` façade.
