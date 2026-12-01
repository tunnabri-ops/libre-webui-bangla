# 💬 libre-webui-bangla

[![AI Chat](https://img.shields.io/badge/type-ai%20chat-blue)](https://github.com/tunnabri-ops/libre-webui-bangla)
[![Language](https://img.shields.io/badge/UI-Bangla%20%2B%20English-orange)](https://github.com/tunnabri-ops/libre-webui-bangla)

**Bangla AI chat on your own machine — local models with Ollama, plus Groq, OpenRouter, Gemini, Mistral and DeepSeek, with a free no-key fallback.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

## ✨ Features

- **One-command install** — `docker-compose.yml` runs Ollama (`:11434`) and the chat UI (`:3000`) together
- **Providers** (see `bangla-config.json`): Ollama (no key, local), Groq, OpenRouter, Gemini, Mistral, DeepSeek
- **Bangla UI** — Bangla interface flag in the config
- **Free no-key fallback** — `text.pollinations.ai`, used only when you explicitly select it in Settings

## 🚀 How to use

```bash
docker compose up -d
```

Then open http://localhost:3000 and pull a model:

```bash
docker exec -it <ollama-container> ollama pull qwen2.5:7b
```

## ⚠️ Honest limits

- Needs Docker and a server — it will **not** run as a static GitHub Pages site.
- The Docker-socket Work sandbox stays **disabled by default** — it is root-equivalent host control, so do not enable it casually.

## 🇧🇩 বাংলা

**লিব্রে ওয়েবইউআই বাংলা — নিজের কম্পিউটারে বাংলা AI চ্যাট।**

- `docker compose up -d` চালিয়ে http://localhost:3000 খুলুন
- লোকাল মডেল (Ollama) অথবা Groq / OpenRouter / Gemini — নিজের কী ব্যবহার করুন
- ফ্রি fallback শুধু আপনি নিজে সিলেক্ট করলেই চলবে

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like; credit is appreciated.
