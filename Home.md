# Colab Model Station Documentation Wiki

> **Language**: **English** · [繁體中文](Home-zh)

Welcome to the technical documentation and operation manual for **`colab-model-station`** (hosted at `colab-inference-node`).

`colab-model-station` is an automated, production-grade infrastructure designed to turn Google Colab GPU runtimes into headless, private AI inference servers accessible from local workstations (macOS, Linux, WSL, Windows) via Tailscale Mesh networking, Cloudflare tunnels, or VS Code Remote Tunnels.

---

## 1. System Architecture

```
                      Local Developer Workstation
         [Python CLI / station_ctl / Cursor / OpenCode / Web UI]
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         ▼ (Tailscale Mesh)        ▼ (Cloudflare Tunnel)     ▼ (VS Code Tunnel)
   100.x.y.z:8000/8188       https://*.trycloudflare.com   https://vscode.dev/tunnel
         └─────────────────────────┼─────────────────────────┘
                                   │
┌──────────────────────────────────▼────────────────────────────────────────┐
│                        Google Colab GPU VM                                │
│                                                                           │
│  ┌──────────────────────┐  ┌──────────────────────┐  ┌─────────────────┐  │
│  │   Diffusers Engine   │  │      LLM Engine      │  │  ComfyUI Engine │  │
│  │ (FLUX.1 / SDXL / LoRA)│  │    (vLLM / Ollama)   │  │(Headless Graph) │  │
│  │      Port: 8000      │  │   Port: 8000 / 11434 │  │   Port: 8188    │  │
│  └──────────────────────┘  └──────────────────────┘  └─────────────────┘  │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                         Multimodal Engines                          │  │
│  │  • VLM: Qwen2-VL (Visual QA & Document OCR)                         │  │
│  │  • Audio: OpenAI Whisper (ASR & Speech Synthesis)                   │  │
│  │  • Embedding: MiniLM / BGE-M3 (Vector Embeddings & Reranking)       │  │
│  │  • Video: CogVideoX (Text-to-Video Diffusion)                       │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │             Automated Safeguards & Storage Management               │  │
│  │  • Idle Watchdog (Terminates VM after inactivity via unassign)      │  │
│  │  • HF Cache Prefetcher (Multi-threaded fast weight download)        │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Hardware Profiles & VRAM Allocation

The framework automatically profiles runtime GPU memory and applies optimal precision and offload configurations:

| Hardware Tier | VRAM Capacity | Recommended Engine & Precision | Recommended Models |
| :--- | :--- | :--- | :--- |
| **Enterprise (A100-SXM4)** | **80 GB (81,920 MB)** | Full precision (`bf16` / `fp16`), Zero Offload (`applied_offload = "none"`) | • **FLUX.1 [dev]** (12B, unquantized BF16)<br>• **DeepSeek-R1-Distill-32B**<br>• **Qwen2.5-Coder-32B**<br>• **SDXL / CyberRealistic XL** |
| **High Tier (L4)** | **24 GB (24,576 MB)** | FP8 or AWQ Quantization, Model Offload | • **FLUX.1 [schnell] / [dev]** (FP8, Model Offload)<br>• **Qwen2.5-Coder-14B-AWQ**<br>• **SDXL 1.0** (FP16 Native) |
| **Standard (T4)** | **15 GB (15,360 MB)** | FP8 Sequential Offload or GGUF Q4 | • **SDXL Base 1.0** (FP16, Model Offload)<br>• **Qwen2.5-Coder-7B** (Ollama Q4_K_M)<br>• **Whisper-Tiny / MiniLM** |

---

## 3. Verified Model Catalog

All engines below have been tested and verified on the NVIDIA A100-SXM4-80GB runtime:

```bash
bash engine.sh list
```

- **Text-to-Image Diffusion**:
  - `black-forest-labs/FLUX.1-dev` (12B Flow Transformer + T5-XXL in BF16)
  - `black-forest-labs/FLUX.1-schnell` (12B Apache-2.0 4-step generation)
  - `stabilityai/stable-diffusion-xl-base-1.0` (Flagship 3.5B latent diffusion)
  - `cyberdelia/CyberRealisticXL` (Photorealistic human anatomy & skin texture fine-tune)
- **Large Language Models**:
  - `qwen2.5-coder:7b` / `14b` / `32b` (Ollama & vLLM)
  - `deepseek-r1:8b` / `32b` (Ollama & vLLM)
- **Vision-Language Models (VLM)**:
  - `Qwen/Qwen2-VL-2B-Instruct` (Visual QA and document OCR)
  - `Qwen/Qwen2-VL-7B-Instruct` (Document table/LaTeX extraction)
- **Audio AI Models**:
  - `openai/whisper-tiny` (Fast speech transcription with chunk timestamps)
  - `openai/whisper-large-v3` (Multilingual speech recognition)
- **Dense Embedding & Reranking**:
  - `sentence-transformers/all-MiniLM-L6-v2` (384-dimensional dense vectors, >8,000 sent/s)
  - `BAAI/bge-m3` (1024-dimensional multilingual embeddings & cross-attention reranking)
- **Video Diffusion Models**:
  - `THUDM/CogVideoX-2b` (2B parameter text-to-video diffusion)

---

## 4. Documentation Index

Explore the detailed tutorials for each component:

### Core Inference Engines
1. **[Diffusers Engine Tutorial](Diffusers-Engine)**: Deploying FLUX.1-dev, SDXL, CyberRealistic XL, and dynamic hot-swapping of LoRAs.
2. **[LLM Engine Tutorial](LLM-Engine)**: vLLM and Ollama setup, OpenAI-compatible streaming endpoints, and TTFT benchmarks.
3. **[ComfyUI Engine Tutorial](ComfyUI-Engine)**: Headless ComfyUI runner, API client integration, and workflow execution.
4. **[Multimodal Engines Tutorial](Multimodal-Engines)**: Vision-Language (Qwen2-VL), Audio (Whisper), Vector Embeddings (MiniLM), and Video (CogVideoX).

### Studio & Applied Workflows
5. **[Precision Inpainting & Styling Tutorial](Precision-Inpainting-and-Editing)**: Garment replacement, commercial apparel styling, and 100% identity retention with FLUX.1-Fill.

### Infrastructure & Operations
6. **[Networking & Remote Access](Tunnels-and-Security)**: Connecting local workstations via Tailscale, Cloudflare, and VS Code Remote.
7. **[Safeguards & Cost Control](Watchdog-and-Cost-Control)**: Compute unit guardian, idle monitor, and automated teardown.
8. **[Troubleshooting Guide](Troubleshooting)**: Root-cause analysis and mitigation for ComfyUI GUI loading, Tailscale UDP drops, CUDA OOM, and port conflicts.
