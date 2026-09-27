# ComfyUI 工作流引擎（無頭後台服務）

> **語言**: [English](ComfyUI-Engine) · **繁體中文**

**ComfyUI 工作流引擎**提供一個無頭（Headless）、完全基於 API 驅動的 ComfyUI 守護進程，監聽 8188 埠。它允許本地工作站、遠端客戶端與自動化流程在無圖形介面瀏覽器的情況下，直接提交並執行複雜的節點式影像生成計算圖。

---

## 1. 快速開始

### 1.1 初始化與安裝 ComfyUI
克隆官方 ComfyUI 倉庫並安裝完整環境依賴：

```bash
bash engine.sh setup comfyui
```
此命令會自動完成：
- `/content/ComfyUI` 倉庫下載與初始化
- 核心 `requirements.txt` 依賴庫安裝
- `websocket-client` 串流工作流執行模組配置

### 1.2 服務生命週期管理
```bash
# 啟動 ComfyUI 守護進程（監聽 8188 埠）
bash engine.sh comfyui start

# 指定顯存配置模式啟動 (auto, low, high)
bash engine.sh comfyui start --vram auto

# 檢查服務運行狀態與 GPU 顯存配置
bash engine.sh comfyui status

# 即時追蹤執行日誌
bash engine.sh comfyui logs -f

# 終止 ComfyUI 進程並釋放顯存
bash engine.sh comfyui stop
```

---

## 2. 程式化 Python 客戶端 (`ComfyUIClient`)

本框架內建 [`ComfyUIClient`](file:///content/colab-inference-node/engines/comfyui_engine/client.py)，支援透過 HTTP/WebSocket 提交計算圖 Prompt 並自動下載生成之圖像。

### 範例：提交 API Prompt 工作流計算圖
```python
import json
from pathlib import Path
from engines.comfyui_engine.client import ComfyUIClient

# 初始化指向本地或遠端 ComfyUI 實例的客戶端
client = ComfyUIClient(host="127.0.0.1", port=8188)

# 驗證服務是否存活
assert client.is_alive(), "ComfyUI 守護進程無法連線"

# 讀取標準 API 工作流計算圖 JSON
workflow_path = Path("engines/comfyui_engine/workflows/sdxl_base_api.json")
prompt_graph = json.loads(workflow_path.read_text())

# 動態替換正向提示詞節點文字
# （在標準 SDXL 工作流中，節點 '6' 為 CLIPTextEncode 正向提示詞）
if "6" in prompt_graph:
    prompt_graph["6"]["inputs"]["text"] = "A futuristic glass skyscraper in a lush rainforest, 8k photorealistic"

# 提交工作流任務至佇列
prompt_id = client.queue_prompt(prompt_graph)
print(f"工作流任務已提交，Prompt ID: {prompt_id}")

# 等待節點圖執行完畢並取得生成圖像位元組
image_bytes_list = client.wait_for_completion(prompt_id, timeout=120)

for idx, img_bytes in enumerate(image_bytes_list):
    out_file = Path(f"comfyui_output_{idx}.png")
    out_file.write_bytes(img_bytes)
    print(f"生成圖像已儲存至: {out_file.resolve()}")
```

---

## 3. 工作流範本目錄

預先配置且支援無頭執行的工作流計算圖檔案位於 [`engines/comfyui_engine/workflows/`](file:///content/colab-inference-node/engines/comfyui_engine/workflows)：

- `sdxl_base_api.json`：標準 SDXL 1.0 生成工作流（CheckpointLoaderSimple -> EmptyLatentImage -> CLIPTextEncode -> KSampler -> VAEDecode -> SaveImage）。
- `flux_schnell_api.json`：FLUX.1 [schnell] 4 步極速生成工作流，具備雙文字編碼器條件輸入。

---

## 4. 自動化診斷測試

使用 [`tools/test_comfyui.py`](file:///content/colab-inference-node/tools/test_comfyui.py) 驗證 ComfyUI 服務健康狀態、硬體加速設備識別、節點定義庫註冊與任務佇列狀態：

```bash
python3 tools/test_comfyui.py --endpoint "http://127.0.0.1:8188"
```
測試輸出：
```
================================================================================
Colab Model Station - ComfyUI Test Suite running against http://127.0.0.1:8188
================================================================================
[TEST] 1. Verifying /system_stats endpoint...
  [PASS] ComfyUI responsive. Hardware: cuda:0 NVIDIA A100-SXM4-80GB (79.3 GB VRAM)
[TEST] 2. Verifying /object_info endpoint (node definitions)...
  [PASS] Node registry verified (965 nodes available).
[TEST] 3. Verifying /queue endpoint...
  [PASS] Queue status verified (running: 0, pending: 0).
================================================================================
ALL COMFYUI TESTS PASSED SUCCESSFULLY.
================================================================================
```

---

## 5. 視覺化 Web GUI 介面連線與穿透選項

若需直接於瀏覽器中使用 ComfyUI 視覺化節點畫布：

1. **Cloudflare 公網安全通道（推薦，長連線 WebSocket 穩定不中斷）**：
   ```bash
   bash engine.sh tunnel cloudflare up 8188
   ```
2. **Tailscale Layer 7 HTTP 反向代理**：
   ```bash
   bash engine.sh tunnel tailscale serve 8188
   # 於瀏覽器開啟：http://colab-model-station:8188
   ```
3. **Google Colab 原生內建視窗代理**：
   ```python
   from google.colab.output import serve_kernel_port_as_window
   serve_kernel_port_as_window(8188, anchor_text="開啟 ComfyUI 前端介面")
   ```

若遇 WebSocket 斷線、Logo 無限旋轉加載或 UDP 掉包異常，請參閱 [故障排除與診斷指南](Troubleshooting-zh)。
