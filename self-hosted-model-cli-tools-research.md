# Self-Hosted Model Support in Coding CLI Tools

Research compiled on 2026-03-29.

## OpenCode

**Repository:** [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) (~132K stars, TypeScript, MIT license)
**By:** Anomaly (the team behind terminal.shop)
**Status:** Actively developed (6,170+ open issues as of March 2026)

OpenCode is an open-source AI coding agent built for the terminal. It features a client/server architecture, two built-in agents ("build" for full-access development, "plan" for read-only analysis), desktop apps, and IDE extensions for VS Code, Cursor, Zed, Windsurf, and VSCodium.

**Yes, fully supports self-hosted models.** Supports 75+ LLM providers and is provider-agnostic. Works with any inference server exposing an OpenAI-compatible `/v1` endpoint.

### Self-Hosted Configuration

Config file locations: `~/.config/opencode/opencode.json` (global) or `opencode.json` (project root).

Set `LOCAL_ENDPOINT` environment variable or configure in `opencode.json`:

```bash
LOCAL_ENDPOINT=http://localhost:11434/v1   # Ollama
```

Or use the `@ai-sdk/openai-compatible` adapter in config:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen3:8b-16k",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen3:8b-16k": {
          "name": "Qwen3 8B (16k context)",
          "tools": true
        }
      }
    }
  }
}
```

### Supported Backends
- **Ollama** (confirmed working: Qwen3 family — 8b, 4b, 30b, 480b)
- **vLLM** (model key must match vLLM's model ID exactly)
- **LM Studio** (baseURL: `http://127.0.0.1:1234/v1`)
- **Docker Model Runner (DMR)**
- **Any OpenAI-compatible API** (llama.cpp, text-generation-webui, etc.)

### Cloud Providers Also Supported
OpenAI, Anthropic, Google Gemini, xAI (Grok), AWS Bedrock, Groq, Azure OpenAI, Google Vertex AI, OpenRouter, Vercel AI Gateway, Cloudflare AI Gateway

### Important Notes
- Self-hosted models **must support the OpenAI tools API format** (function/tool calling) and SSE streaming
- Ollama defaults to 4K context even if the model supports more — must manually increase (e.g., `/set parameter num_ctx 16384` in Ollama then `/save`)
- 32K+ token context window recommended for complex coding tasks
- GPU acceleration strongly recommended
- Not all models support tool calling — Mistral Nemo and Granite can analyze but cannot create files
- Switch between configured models at runtime with the `/models` command
- SDKs available in Python, JavaScript/TypeScript, and Go
- Community repo for auto model syncing: [github.com/groxaxo/opencode-local-setup](https://github.com/groxaxo/opencode-local-setup)

---

## Comprehensive Tool Comparison

### Aider
- **Website:** [aider.chat](https://aider.chat/) | ~39K GitHub stars
- **Self-hosted:** Yes, extensive support
- **Backends:** Ollama (`ollama_chat/<model>` prefix), any OpenAI-compatible API (`openai/<model>` prefix), vLLM, LM Studio. Uses LiteLLM under the hood.
- **Config:** `OLLAMA_API_BASE=http://127.0.0.1:11434` for Ollama, or `OPENAI_API_BASE=<endpoint>` for OpenAI-compatible servers. Also `--openai-api-base` flag.
- **Notes:** Most mature option. Git-native workflow. Auto-manages Ollama context window. Less capable local models may struggle with formatted code edits.

### Goose (by Block/Square)
- **Website:** [block.github.io/goose](https://block.github.io/goose/) | 27K+ GitHub stars
- **Self-hosted:** Yes
- **Backends:** Ollama, OpenAI, Anthropic, Gemini, Groq, 25+ providers total
- **Config:** Configure providers via Goose CLI setup
- **Notes:** Apache 2.0 license. Supports MCP (Model Context Protocol) with 3,000+ MCP servers. Contributed to Linux Foundation's Agentic AI Foundation (Dec 2025). Free and open source.

### OpenAI Codex CLI
- **Website:** [github.com/openai/codex](https://github.com/openai/codex)
- **Self-hosted:** Yes
- **Backends:** Built-in `--oss` flag validates and uses Ollama directly. Also supports any Chat Completions / Responses API via `config.toml`.
- **Config:** `codex --oss` for Ollama, or configure custom providers in `config.toml`
- **Community fork:** [Open Codex](https://github.com/codingmoh/open-codex) — fully open-source, runs 100% locally with Ollama, no API key required.

### Claude Code
- **Self-hosted:** Yes (since Ollama v0.14.0+, January 2026)
- **Backends:** Ollama (via Anthropic Messages API compatibility), OpenRouter, LiteLLM proxy, llama.cpp
- **Config:**
  ```bash
  ANTHROPIC_BASE_URL="http://localhost:11434"
  ANTHROPIC_AUTH_TOKEN="ollama"
  CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
  claude --model <model-name>
  ```
- **Recommended models:** glm-4.7-flash (128K context, tool-calling), qwen3.5, kimi-k2.5
- **Notes:** Local inference is significantly slower (~55s for "Hi" on M1 Max 64GB). Recommend 32GB+ RAM minimum.

### Cline CLI 2.0
- **Website:** [docs.cline.bot](https://docs.cline.bot/)
- **Self-hosted:** Yes
- **Backends:** Ollama, OpenRouter, Anthropic, OpenAI, Google, Mistral, AWS Bedrock, Azure, GCP Vertex
- **Config:** Full terminal UI rebuilt from VS Code extension. Supports `-y` flag for full autonomy (CI/CD), `--json` for structured output.
- **Recommended model:** Qwen 2.5 Coder 32B for local use. Enable "compact prompts" to reduce prompt size by 90%.
- **Notes:** Apache 2.0 license.

### Kilo Code CLI
- **Website:** [kilo.ai](https://kilo.ai/)
- **Self-hosted:** Yes (recently added)
- **Backends:** Ollama (local at `http://localhost:11434`), LM Studio, remote Ollama with API key, SSH tunnel via port forwarding
- **Config:** Configure Ollama in API Provider settings. Set context window (num_ctx) to at least 32K.
- **Recommended models:** qwen3-coder:30b or devstral:24b. Requires 24GB+ VRAM or 32GB+ unified RAM.

### Qwen Code
- **Website:** [qwen.ai/qwencode](https://qwen.ai/qwencode) | [GitHub](https://github.com/QwenLM/qwen-code)
- **Self-hosted:** Yes
- **Backends:** OpenAI-compatible APIs, Anthropic-compatible APIs, Gemini-compatible APIs, Qwen OAuth (1,000 free requests/day), Alibaba Cloud ModelStudio
- **Config:** `npm install -g @qwen-code/qwen-code`. Supports Ollama, LM Studio, MLX-LM, llama.cpp, KTransformers, vLLM, SGLang.
- **Key model:** Qwen3-Coder-Next (3B active / 80B total params, 256K context) — runs on 46GB RAM. Fork of Gemini CLI optimized for Qwen3-Coder.

### Gemini CLI
- **Website:** [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
- **Self-hosted:** Not natively (p3 feature request), but possible via workarounds
- **Backends:** Google Gemini natively. Local models via LiteLLM proxy (`GOOGLE_GEMINI_BASE_URL` redirect), or community forks: **Open Gemini CLI** (any OpenAI-compatible API), **Ollama Code** (fork for local Ollama).
- **Notes:** PR #3711 for native Ollama integration exists but not merged as of this writing.

### Tabby
- **Website:** [tabbyml.com](https://www.tabbyml.com/) | 32K+ GitHub stars
- **Self-hosted:** Yes — this is its primary design purpose
- **Backends:** Runs entirely on your infrastructure. Supports CodeLlama, StarCoder, CodeGen, CodeGemma, CodeQwen via GGUF models. GPU-accelerated (CUDA, Metal, BLAS).
- **Config:** `tabby serve --model <model> --device cuda`. Docker deployment available.
- **Notes:** Primarily a server that IDE extensions connect to, rather than a standalone terminal agent. Has OpenAPI interface. Provides code completion, chat, inline edits, and repository indexing.

### Elia
- **Website:** [github.com/darrenburns/elia](https://github.com/darrenburns/elia)
- **Self-hosted:** Yes
- **Backends:** Ollama, LocalAI, plus cloud providers (ChatGPT, Claude, etc.)
- **Config:** TOML config file with models like `ollama/llama3`. Keyboard-centric TUI with SQLite storage.
- **Notes:** More of a general-purpose LLM chat TUI than a specialized coding agent.

---

## Inference Serving Platforms (Self-Hosted Backends)

### Modular Mammoth + MAX

**Website:** [modular.com/mammoth](https://www.modular.com/mammoth) | [Docs](https://docs.modular.com/mammoth/)
**GitHub:** [github.com/modular/modular](https://github.com/modular/modular)

Mammoth is a **Kubernetes-native distributed AI serving tool** by Modular (creators of Mojo and the MAX inference platform). It is not a coding CLI tool itself — it's a **self-hosted inference backend** that coding CLI tools can connect to.

**Architecture:**
- **MAX** is the underlying high-performance inference engine
- **Mammoth** is the orchestration/scaling layer on top of MAX
- Together they provide production-grade LLM serving with intelligent routing, disaggregated inference, and multi-model support

**Key Features:**
- **Disaggregated inference:** Separates prefill (prompt processing) and decode (token generation) into specialized nodes for optimal performance
- **Intelligent routing:** Distributes traffic based on hardware load, GPU memory, and caching states — 2x+ improved throughput vs standard load balancing in multi-turn chat benchmarks
- **Multi-model support:** Serve multiple models simultaneously across different hardware
- **Hardware portability:** NVIDIA GPUs, AMD GPUs (MI300/MI325), CPUs, and Apple Silicon
- **Vertically integrated stack:** MAX → Mojo → hardware, each layer optimized together

**OpenAI-Compatible API: Yes**

MAX serves models at `http://0.0.0.0:8000/v1` with OpenAI-compatible endpoints:
- `/v1/chat/completions`
- `/v1/batches` (batch inference)

No API key required for local deployments.

**Connecting Coding CLI Tools to Mammoth/MAX:**

Since Mammoth/MAX exposes an OpenAI-compatible `/v1` endpoint, any coding CLI tool that supports OpenAI-compatible APIs can connect:

```bash
# Aider
OPENAI_API_BASE=http://localhost:8000/v1 aider --model openai/<model-name>

# OpenCode (opencode.json)
# Set baseURL to http://localhost:8000/v1 in provider config

# Goose
# Configure as OpenAI-compatible provider pointing to localhost:8000

# Claude Code (via proxy)
ANTHROPIC_BASE_URL="http://localhost:8000" claude --model <model-name>
```

**How it Compares to Other Inference Backends:**

| Feature | Mammoth/MAX | Ollama | vLLM |
|---------|------------|--------|------|
| Primary use case | Enterprise/production scale | Local development | Production serving |
| Multi-node scaling | Yes (Kubernetes-native) | No (single machine) | Yes (distributed) |
| Disaggregated inference | Yes | No | Experimental |
| Intelligent routing | Yes | No | No |
| Multi-model serving | Yes | Yes | Limited |
| Setup complexity | Higher (Kubernetes) | Very low | Medium |
| Hardware support | NVIDIA, AMD, CPU, Apple Silicon | NVIDIA, AMD, CPU, Apple Silicon | Primarily NVIDIA |
| OpenAI-compatible API | Yes | Yes | Yes |

**Availability:**
- **MAX** can be installed locally for single-machine use (`max serve`)
- **Mammoth** (distributed scaling) requires Kubernetes and is available in Modular's Dedicated Endpoint or Enterprise editions
- Modular raised $250M in September 2025 to scale the platform

**When to use Mammoth vs Ollama:**
- Use **Ollama** for local development, single-machine inference, quick experimentation
- Use **Mammoth/MAX** for production deployments, multi-GPU/multi-node scaling, enterprise workloads with high throughput requirements
- Use **MAX locally** (without Mammoth) as a middle ground — better performance than Ollama for supported models on a single machine

---

## Summary Table

| Tool | Self-Hosted? | Ollama | vLLM | LM Studio | OpenAI-compat API | Primary Language |
|------|-------------|--------|------|-----------|-------------------|-----------------|
| **OpenCode** | Yes | Yes | Yes | Yes | Yes | TypeScript |
| **Aider** | Yes | Yes | Yes | Yes | Yes | Python |
| **Goose** | Yes | Yes | — | — | Yes | Rust |
| **Codex CLI** | Yes | Yes (`--oss`) | — | — | Yes (config.toml) | TypeScript |
| **Claude Code** | Yes* | Yes* | — | — | Via proxy | TypeScript |
| **Cline CLI 2.0** | Yes | Yes | — | — | Yes | TypeScript |
| **Kilo Code CLI** | Yes | Yes | — | Yes | Yes | TypeScript |
| **Qwen Code** | Yes | Yes | Yes | Yes | Yes | TypeScript |
| **Gemini CLI** | Workaround | Via proxy | — | — | Via fork | TypeScript |
| **Tabby** | Yes (core) | N/A | — | — | Own server | Rust |
| **Elia** | Yes | Yes | — | — | Yes | Python |

*Claude Code requires Ollama v0.14.0+

---

## Top Recommendations for Self-Hosted Use

1. **Aider** — Most mature, widest model support, best documentation for local setups, git-native workflow
2. **OpenCode** — 75+ providers, excellent TUI, strong community support for local models
3. **Goose** — Full agent capabilities, MCP support, Ollama integration, open source
4. **Codex CLI** — Simple `--oss` flag for instant Ollama support
5. **Cline CLI 2.0** — Full CI/CD support, good for automation pipelines

## Recommended Self-Hosted Models for Coding

- **Qwen3-Coder** / **Qwen 2.5 Coder 32B** — Strong coding performance
- **DeepSeek Coder V2** — Good balance of size and capability
- **Devstral 24B** — Mistral's coding model
- **GLM-4.7-Flash** — 128K context, tool-calling support
- **CodeLlama 34B** — Meta's coding-focused model

---

## Sources

- [OpenCode Official Site](https://opencode.ai/)
- [OpenCode Providers Docs](https://opencode.ai/docs/providers/)
- [Ollama + OpenCode Integration](https://docs.ollama.com/integrations/opencode)
- [Aider LLM Docs](https://aider.chat/docs/llms.html)
- [Goose Official Docs](https://block.github.io/goose/)
- [Codex CLI Docs](https://developers.openai.com/codex/cli)
- [Claude Code + Ollama (Ollama Docs)](https://docs.ollama.com/integrations/claude-code)
- [Cline CLI 2.0 (DevOps.com)](https://devops.com/cline-cli-2-0-turns-your-terminal-into-an-ai-agent-control-plane/)
- [Kilo Code Ollama Docs](https://kilo.ai/docs/ai-providers/ollama)
- [Qwen Code GitHub](https://github.com/QwenLM/qwen-code)
- [Tabby GitHub](https://github.com/TabbyML/tabby)
- [Elia GitHub](https://github.com/darrenburns/elia)
- [Modular Mammoth Product Page](https://www.modular.com/mammoth)
- [Modular Mammoth Docs](https://docs.modular.com/mammoth/)
- [Introducing Mammoth Blog Post](https://www.modular.com/blog/introducing-mammoth-enterprise-scale-genai-deployments-made-simple)
- [MAX Container / OpenAI-compatible API](https://docs.modular.com/max/container/)
- [OpenCode GitHub (anomalyco/opencode)](https://github.com/anomalyco/opencode)
- [OpenCode + vLLM Self-Hosted](https://cefboud.com/posts/coding-agent-self-hosted-llm-opencode-vllm/)
- [OpenCode + Docker Model Runner](https://www.docker.com/blog/opencode-docker-model-runner-private-ai-coding/)
