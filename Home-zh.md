# Colab Model Station 技術文件知識庫

> **語言**: [English](Home) · **繁體中文**

歡迎使用 **`colab-model-station`**（託管於 `colab-inference-node`）的系統架構文件與模組操作手冊。

`colab-model-station` 是一套自動化、生產級的開源基礎設施，專為將 Google Colab GPU 雲端執行環境轉化為私有、無頭（Headless）的深度學習推論節點而設計。開發者可從本地工作站（macOS、Linux、WSL、Windows）透過 Tailscale Mesh 私有虛擬網格、Cloudflare 公網通道或 VS Code Remote Tunnel 進行低延遲、安全的遠端存取與調度。

---

## 1. 系統整體架構

```
                      本地開發者工作站 (Local Workstation)
          [Python CLI / station_ctl / Cursor / OpenCode / Web UI]
                                    │
          ┌─────────────────────────┼─────────────────────────┐
          ▼ (Tailscale Mesh 私網)   ▼ (Cloudflare 公網通道)   ▼ (VS Code 遠端通道)
    100.x.y.z:8000/8188       https://*.trycloudflare.com   https://vscode.dev/tunnel
          └─────────────────────────┼─────────────────────────┘
                                    │
┌──────────────────────────────────▼────────────────────────────────────────┐
│                        Google Colab GPU 執行個體                          │
│                                                                           │
│  ┌──────────────────────┐  ┌──────────────────────┐  ┌─────────────────┐  │
│  │   Diffusers 擴散引擎 │  │       LLM 引擎       │  │  ComfyUI 引擎   │  │
│  │ (FLUX.1 / SDXL / LoRA)│  │    (vLLM / Ollama)   │  │ (無頭工作流節點)│  │
│  │      Port: 8000      │  │   Port: 8000 / 11434 │  │   Port: 8188    │  │
│  └──────────────────────┘  └──────────────────────┘  └─────────────────┘  │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                           多模態推論引擎群                          │  │
│  │  • VLM: Qwen2-VL（視覺問答與文件 OCR 解析）                         │  │
│  │  • Audio: OpenAI Whisper（語音辨識與時間戳分段）                    │  │
│  │  • Embedding: MiniLM / BGE-M3（高維向量檢索與語義重排）             │  │
│  │  • Video: CogVideoX（文字生成視訊擴散模型）                         │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                     自動化防護與儲存管理機制                        │  │
│  │  • 閒置守護進程 Watchdog（超時自動調用 unassign 釋放 VM 防止扣點）  │  │
│  │  • HF 權重多線程預取緩存器（快取管理與極速下載）                    │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 硬體設定檔與顯存 (VRAM) 分配矩陣

本框架會自動偵測執行環境中的 GPU 硬體規格，並動態配置最佳推論精度與卸載策略：

| 硬體等級 | 顯存容量 (VRAM) | 推薦引擎與運算精度 | 推薦模型配置 |
| :--- | :--- | :--- | :--- |
| **企業旗艦 (A100-SXM4)** | **80 GB (81,920 MB)** | 原生全精度 (`bf16` / `fp16`)，完全不卸載 (`applied_offload = "none"`) | • **FLUX.1 [dev]** (12B，原生未量化 BF16)<br>• **DeepSeek-R1-Distill-32B**<br>• **Qwen2.5-Coder-32B**<br>• **SDXL / CyberRealistic XL** |
| **高階運算 (L4)** | **24 GB (24,576 MB)** | FP8 或 AWQ 量化，啟用 Model Offload | • **FLUX.1 [schnell] / [dev]** (FP8, Model Offload)<br>• **Qwen2.5-Coder-14B-AWQ**<br>• **SDXL 1.0** (原生 FP16) |
| **標準推論 (T4)** | **15 GB (15,360 MB)** | FP8 循序卸載 (Sequential Offload) 或 GGUF Q4 | • **SDXL Base 1.0** (FP16, Model Offload)<br>• **Qwen2.5-Coder-7B** (Ollama Q4_K_M)<br>• **Whisper-Tiny / MiniLM** |

---

## 3. 已驗證模型目錄

以下模型均已於 NVIDIA A100-SXM4-80GB 實體環境中完成端到端推論測試與效能驗證：

```bash
bash engine.sh list
```

- **文字生成圖像擴散模型 (Text-to-Image Diffusion)**：
  - `black-forest-labs/FLUX.1-dev`（120 億參數 Flow Transformer + T5-XXL，原生 BF16 精度）
  - `black-forest-labs/FLUX.1-schnell`（120 億參數 Apache-2.0 開源 4 步極速生成）
  - `stabilityai/stable-diffusion-xl-base-1.0`（經典 35 億參數潛在擴散模型）
  - `cyberdelia/CyberRealisticXL`（專精於寫實人體結構、皮膚紋理與光影細節之 SDXL 微調模型）
- **大型語言模型 (LLMs)**：
  - `qwen2.5-coder:7b` / `14b` / `32b`（Ollama 與 vLLM）
  - `deepseek-r1:8b` / `32b`（Ollama 與 vLLM）
- **視覺語言模型 (VLM)**：
  - `Qwen/Qwen2-VL-2B-Instruct`（視覺推理與高解析度文件 OCR）
  - `Qwen/Qwen2-VL-7B-Instruct`（結構化表格與複雜排版萃取）
- **語音 AI 模型 (Audio AI)**：
  - `openai/whisper-tiny`（輕量級即時語音轉文字與時間戳記分段）
  - `openai/whisper-large-v3`（多語系高精度語音辨識）
- **密集向量嵌入與重排 (Embedding & Reranking)**：
  - `sentence-transformers/all-MiniLM-L6-v2`（384 維稠密向量，推論吞吐量 >8,000 句/秒）
  - `BAAI/bge-m3`（1024 維多語系語義檢索與交叉注意力重排）
- **視訊生成擴散模型 (Video Diffusion)**：
  - `THUDM/CogVideoX-2b`（20 億參數文字生成視訊模型）

---

## 4. 模組詳細教學指南索引

### 核心推論引擎 (Core Inference Engines)
1. **[Diffusers 擴散引擎教學](Diffusers-Engine-zh)**：FLUX.1-dev、SDXL、CyberRealistic XL 部署與 LoRA 權重動態熱插拔實作。
2. **[LLM 語言模型引擎教學](LLM-Engine-zh)**：vLLM 與 Ollama 雙核心架構、OpenAI 相容串流 API 與 TTFT 延遲基準測試。
3. **[ComfyUI 引擎教學](ComfyUI-Engine-zh)**：無頭後台進程管理、`ComfyUIClient` 工作流排程與自訂節點調用。
4. **[多模態推論引擎教學](Multimodal-Engines-zh)**：視覺語言 (Qwen2-VL)、語音辨識 (Whisper)、向量嵌入 (MiniLM) 與視訊擴散 (CogVideoX)。

### 工作室與應用實戰 (Studio & Applied Workflows)
5. **[精準局部重繪與商業造型教學](Precision-Inpainting-and-Editing-zh)**：服裝局部置換、商業服飾造型重構、以及基於 FLUX.1-Fill 之 100% 原始身分特徵凍結技術。

### 基礎設施與營運 (Infrastructure & Operations)
6. **[遠端連線通道與安全設定](Tunnels-and-Security-zh)**：透過 Tailscale、Cloudflare 與 VS Code Remote 連接本地終端。
7. **[算力守護與成本控制](Watchdog-and-Cost-Control-zh)**：自動閒置監控、防扣點機制與 Colab VM 銷毀解約協定。
8. **[故障排除與診斷指南](Troubleshooting-zh)**：ComfyUI 網頁介面加載異常、Tailscale UDP 掉包、CUDA 顯存耗盡與埠口衝突排除手冊。
