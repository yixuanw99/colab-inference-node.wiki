# Diffusers 擴散引擎（FLUX 與 SDXL）

> **語言**: [English](Diffusers-Engine) · **繁體中文**

**Diffusers 擴散引擎**提供一個基於 FastAPI 構建的高效能無頭（Headless）推論服務，監聽 8000 埠。支援當前最先進的流匹配架構（**FLUX.1-dev**、**FLUX.1-schnell**）與潛在擴散架構（**SDXL 1.0**、**CyberRealistic XL**），並具備零停機時間的動態 LoRA 熱插拔管理功能。

---

## 1. 快速開始

### 啟動服務
使用 `engine.sh` 指定欲載入的模型與運算精度啟動服務：

```bash
# 1. 啟動官方 FLUX.1 [dev] (12B Flow Transformer，原生 BF16 精度)
bash engine.sh diffusers start --model "black-forest-labs/FLUX.1-dev" --precision bf16

# 2. 啟動 FLUX.1 [schnell] (4 步快速生成模型)
bash engine.sh diffusers start --model "black-forest-labs/FLUX.1-schnell" --precision fp8

# 3. 啟動 Stable Diffusion XL Base 1.0
bash engine.sh diffusers start --model "stabilityai/stable-diffusion-xl-base-1.0" --precision fp16

# 4. 啟動 CyberRealistic XL (專精擬真人像與質感的 SDXL 微調模型)
bash engine.sh diffusers start --model "cyberdelia/CyberRealisticXL" --precision fp16
```

### 檢查服務健康狀態
```bash
bash engine.sh diffusers status
```
輸出範例：
```json
{
  "status": "ready",
  "engine": "diffusers",
  "active_model": "black-forest-labs/FLUX.1-dev",
  "active_loras": [],
  "device": "cuda",
  "gpu_name": "NVIDIA A100-SXM4-80GB",
  "vram_allocated_mb": 32229.66,
  "vram_reserved_mb": 33040.0,
  "vram_total_mb": 81152.75,
  "uptime_seconds": 225.5,
  "idle_seconds": 91.1
}
```

### 停止服務
```bash
bash engine.sh diffusers stop
```

---

## 2. 動態 LoRA 微調權重管理

本引擎支援在服務運行期間即時掛載、動態縮放權重比例與卸載 LoRA 配件，**完全不需要重新載入底模或重啟服務**。

### 步驟 1：掛載 LoRA 配件
發送 `POST` 請求至 `/v1/loras/load`：

```bash
curl -s -X POST http://127.0.0.1:8000/v1/loras/load \
  -H "Content-Type: application/json" \
  -d '{
    "lora_id_or_path": "XLabs-AI/flux-RealismLora",
    "adapter_name": "realism",
    "weight_name": "lora.safetensors",
    "weight": 0.85
  }'
```
回應範例：
```json
{
  "status": "loaded",
  "adapter_name": "realism",
  "weight": 0.85,
  "active_loras": [
    {
      "adapter_name": "realism",
      "source": "XLabs-AI/flux-RealismLora",
      "weight": 0.85,
      "weight_name": "lora.safetensors",
      "subfolder": null,
      "loaded_at": 1790532113.57
    }
  ]
}
```

### 步驟 2：檢視當前已載入的 LoRA 清單
```bash
curl -s http://127.0.0.1:8000/v1/loras | jq .
```

### 步驟 3：結合 LoRA 進行圖像生成
可透過命令列客戶端 [`tools/generate.py`](file:///content/colab-inference-node/tools/generate.py) 直接發起生成請求：

```bash
# FLUX.1 [dev] 結合 Realism LoRA
python3 tools/generate.py \
  --prompt "Close-up cinematic photorealistic portrait of an elderly watchmaker with intricate weathered hands repairing a mechanical watch in warm ambient workshop lighting, 8k, ultra-detailed skin textures" \
  --lora realism \
  --lora-weight 0.85 \
  --steps 25 \
  --guidance 3.5 \
  --output /content/colab-inference-node/output_flux.png

# SDXL 結合自訂 LoRA
python3 tools/generate.py \
  --prompt "ikea instructions manual for an electric sports car, technical blueprint line art" \
  --lora ikea \
  --lora-weight 0.90 \
  --steps 20 \
  --guidance 7.5 \
  --output /content/colab-inference-node/output_sdxl.png
```

### 步驟 4：卸載 LoRA 配件
```bash
curl -s -X POST http://127.0.0.1:8000/v1/loras/unload \
  -H "Content-Type: application/json" \
  -d '{"adapter_name": "realism"}'
```

---

## 3. REST API 規格說明

Diffusers 推論服務提供符合 OpenAI 規範的標準 REST API 端點：

### `GET /health`
回傳系統狀態、當前載入之底模、GPU 顯存佔用指標與閒置守護計時器數據。

### `GET /v1/models`
查詢目前模型目錄中註冊的模型檢查點清單。

### `POST /v1/images/generations`
執行文字生成圖像推論。
- **請求參數 (Request Body)**：
  ```json
  {
    "prompt": "String (必要)",
    "negative_prompt": "String (選填，僅適用於 SDXL)",
    "num_inference_steps": 25,
    "guidance_scale": 3.5,
    "width": 1024,
    "height": 1024,
    "seed": 42,
    "return_base64": true,
    "loras": [
      {"adapter_name": "realism", "weight": 0.85}
    ]
  }
  ```
- **回應內容 (Response)**：
  ```json
  {
    "created": 1790532150,
    "generation_time_sec": 21.41,
    "images": [
      {
        "index": 0,
        "path": "/content/colab-inference-node/logs/outputs/gen_1790532150_0.png",
        "url": "/outputs/gen_1790532150_0.png",
        "base64_data": "..."
      }
    ]
  }
  ```

### `POST /v1/loras/load`
- **請求參數**：
  - `lora_id_or_path`：Hugging Face 倉庫識別碼或本機檔案路徑
  - `adapter_name`：此 LoRA 適配器的唯一別名
  - `weight_name`：選填權重檔名（例如 `lora.safetensors`）
  - `weight`：縮放倍率權重（預設為 `1.0`）

### `POST /v1/loras/unload`
- **請求參數**：
  - `adapter_name`：欲卸載的適配器名稱

---

## 4. 自動化診斷測試

執行內建診斷套件以驗證服務健康、生成管線與 LoRA 完整生命週期：

```bash
python3 tools/test_inference.py --endpoint "http://127.0.0.1:8000"
```
測試輸出：
```
[TEST] 1. Verifying /health endpoint... [PASS]
[TEST] 2. Verifying /v1/models endpoint... [PASS]
[TEST] 3. Verifying /v1/images/generations endpoint... [PASS] (Artifacts: 1)
[TEST] 4. Verifying dynamic LoRA loading and unloading... [PASS]
ALL TESTS PASSED SUCCESSFULLY.
```
