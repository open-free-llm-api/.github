<div align="center">

<h1>Open Free LLM API</h1>

<p>
  <strong>Find free LLM APIs, route them locally, and plug them into your coding agents in seconds.</strong><br/>
  Open-source ecosystem powered by <a href="https://freellm.net">freellm.net</a>
</p>

<p>
  <a href="https://freellm.net"><img src="https://img.shields.io/badge/Website-freellm.net-2563eb?style=for-the-badge" alt="freellm.net" /></a>
  <a href="https://github.com/open-free-llm-api/openlapwing/releases/latest"><img src="https://img.shields.io/github/v/release/open-free-llm-api/openlapwing?style=for-the-badge&color=7c3aed&label=Lapwing" alt="Lapwing Latest Release" /></a>
  <a href="https://github.com/open-free-llm-api/awesome-freellm-apis/stargazers"><img src="https://img.shields.io/github/stars/open-free-llm-api/awesome-freellm-apis?style=for-the-badge&color=f59e0b&label=Directory%20Stars" alt="awesome-freellm-apis Stars" /></a>
</p>

</div>

---

## Ecosystem

| Project | Role | Highlights |
|---|---|---|
| **[awesome-freellm-apis](https://github.com/open-free-llm-api/awesome-freellm-apis)** | **Discover** | Daily-updated directory of free LLM APIs across 20+ providers — rate limits, context windows, and direct API key links |
| **[openlapwing](https://github.com/open-free-llm-api/openlapwing)** | **Run & Route** | Lightweight pure-Go local AI gateway & desktop app (macOS / Windows / Linux) — 1-click setup for **Claude Code, Codex, OpenCode, Pi, Antigravity CLI, Hermes & OpenClaw**, cross-protocol translation & automatic `429` failover |
| **[free-llm-models](https://github.com/open-free-llm-api/free-llm-models)** | **CLI Query** | Query and filter free LLM models directly from your terminal (`npx free-llm-models`) |
| **[free-llm-models-python](https://github.com/open-free-llm-api/free-llm-models-python)** | **Python SDK** | Query live free LLM models programmatically from Python (`pip install free-llm-models`) |
| **[freellm.net](https://freellm.net)** | **Web Hub** | Live API status monitor, interactive Playground, config generator, and encrypted API Key Vault |

---

## Featured: Lapwing — Local AI Gateway for Coding Agents

Stop editing JSON/TOML configs by hand or getting cut off by `429` rate limits. **[Lapwing](https://github.com/open-free-llm-api/openlapwing)** puts all your official API keys (Google Cloud Vertex AI, AI Studio, OpenRouter, NVIDIA NIM, Groq, DeepSeek, Ollama, and any OpenAI/Anthropic/Gemini-compatible endpoint) behind one local endpoint (`http://127.0.0.1:8399`).

- **Official APIs Only** — Uses your own official API keys or GCP Service Account credentials; zero consumer-subscription OAuth hijacking or ban risk.
- **1-Click Agent Integration** — Safely configures Claude Code, Codex, OpenCode, Pi, Antigravity CLI, Hermes Agent, and OpenClaw with automatic backup & one-click restore.
- **Smart Routing & `429` Failover** — Cross-protocol translation (OpenAI Chat / Responses / Anthropic Messages / Gemini Native) with automatic failover across free tiers.
- **100% Local-First** — Single pure-Go binary; keys and usage analytics stay in local SQLite (`~/.lapwing/gateway.db`, `0600`).

<div align="center">
  <a href="https://github.com/open-free-llm-api/openlapwing">
    <img src="https://raw.githubusercontent.com/open-free-llm-api/openlapwing/main/assets/screenshots/overview-en.png" alt="Lapwing Desktop Dashboard" width="88%" />
  </a>
</div>

<p align="center">
  <a href="https://github.com/open-free-llm-api/openlapwing/releases/latest"><strong>⬇️ Download Latest Release (macOS / Windows / Linux)</strong></a> ·
  <a href="https://github.com/open-free-llm-api/openlapwing"><strong>⭐ View Lapwing on GitHub</strong></a> ·
  <a href="https://github.com/open-free-llm-api/openlapwing/blob/main/README_ZH.md"><strong>🇨🇳 中文文档</strong></a>
</p>
