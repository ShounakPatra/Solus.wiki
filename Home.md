Welcome to the Solus wiki!
# Welcome to the Solus Wiki

**Solus** is a 100% offline, open-source Android AI studio (Android 11+, ARM64-v8a) with zero telemetry, zero accounts, and zero paywalls.

Use this guide to pick the best model for your phone's RAM, tune performance, and troubleshoot common issues.

---

## 📱 Recommended Models by Phone RAM

| Your Phone RAM | Best Daily Chat Models | Recommended Context | Tips |
| --- | --- | :---: | --- |
| **4–6 GB RAM** | **Gemma 3 270M** (`.task` / `.litertlm`) · **Qwen 2.5 0.5B** (`Q4_K_M`) · **Llama 3.2 1B** (`Q4_K_M`) | `2048` | Set **Auto-unload** to `2m` in *Settings → Chat defaults*. |
| **8 GB RAM** | **Llama 3.2 1B** (`Q4_K_M`) · **Gemma 4 E2B IT** (`.litertlm` / GGUF) · **Qwen 3.5 4B** (`Q4_K_M`) | `2048–4096` | Unload large 4B models before switching apps or running image gen. |
| **12 GB+ RAM** | **Qwen 3.5 4B** (`Q4_K_M` / `Q8_0`) · **Gemma 4 E4B** · **7B–8B GGUF** (`Q4_K_M`) | `4096–8192` | Great for long RAG sessions, vision models, and NPU/Vulkan acceleration. |

> **Tip:** Always prefer **`.gguf` (`Q4_K_M`)** or official **`.litertlm`** exports over raw `.tflite` conversions — GGUF memory-maps weights and uses far less startup RAM.

---

## 🎙️ Setting Up Hands-Free Offline Voice

1. Open **Models → Specialized Models** and download:
   - **Silero VAD** (~2 MB — detects when you start/stop speaking)
   - **Whisper STT** (offline speech-to-text)
   - **TinyVoca TTS** (~8 MB — neural voice with sample-exact live word highlighting)
2. Tap the **voice orb** in the chat bar to start a continuous hands-free call.
3. Speak over Solus at any time to trigger instant **barge-in interruption**.

*(TinyVoca stays unloaded at `0 MB` RAM on startup and only initializes when you press a speaker button or enter Voice Mode.)*

---

## 🎨 Offline 512×512 Image Generation

1. Download **`MiniT2I B/16 (512×512 Flow)`** (~313 MB) from **Model Manager**.
2. Requires **8 GB+ RAM** recommended (Solus automatically unloads your active chat LLM first on 8 GB devices to prevent OOM kills).
3. Runs on ONNX CPU/XNNPACK — expect ~60–75 seconds per `512×512` image on mid-range SoCs (e.g., MediaTek Dimensity 7300 / Snapdragon 7 Gen 1).

---

## 📚 Offline Document Q&A (RAG)

- Tap **`+ → Files (RAG)`** in any chat to attach text-based **PDF, DOCX, TXT, or code** files.
- Download the optional **`potion-base-2M`** embedder (~7.5 MB) in Model Manager for faster Rust-accelerated semantic retrieval with collapsible **Sources** citations.
- Scanned image-only PDFs require a Vision-capable model (such as **Gemma 4 E2B IT**).

---

## 🔌 Free Local OpenAI-Compatible API Server

Turn your phone into a local AI server for Obsidian, Termux, or LAN tools:
- Endpoints: `/v1/models`, `/v1/chat/completions` (streaming SSE & non-streaming), and `/v1/embeddings`.
- Binds to **`127.0.0.1` (localhost)** by default; enabling **LAN mode** requires a generated bearer token and displays a persistent notification with a quick-stop button.

---

## 🛠️ Common Troubleshooting

- **App closed while idle (`Low Memory Process Kill / LMK`):** Normal Android memory management when a large 4B model sits loaded in the background on an 8 GB phone. Lower **Context length** to `2048` and set **Auto-unload** to `2m`.
- **`Context capacity exceeded` / token limit reached:** Start a fresh chat or shorten the prompt/attachments (some compact exports like `FastVLM 0.5B` cap at `1,280` tokens).
- **NPU initialization warning:** Not every model or SoC revision supports NPU delegates. Solus automatically falls back to **Vulkan GPU** or **CPU** without locking out NPU for other models.
- **Slow generation on mid-range phones:** Switch threads to **4** (matching performance cores on Dimensity 7xxx / Snapdragon 7xx) and test **CPU vs. Vulkan** using Solus's built-in benchmark tool.

---

## 🔗 Useful Links

- **[Latest Releases & Signed APKs](https://github.com/ShounakPatra/Solus/releases)**
- **[Community Device Benchmarks & Compatibility (#56)](https://github.com/ShounakPatra/Solus/issues/56)**
- **[Report a Bug or Crash](https://github.com/ShounakPatra/Solus/issues)**
- **[Privacy Policy](https://github.com/ShounakPatra/Solus/blob/main/PRIVACY_POLICY.md)** · **[Security Policy](https://github.com/ShounakPatra/Solus/blob/main/SECURITY.md)**
