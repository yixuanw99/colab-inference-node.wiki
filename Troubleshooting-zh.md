# 故障排除與診斷指南 (Troubleshooting)

> **語言**: [English](Troubleshooting) · **繁體中文**

本手冊彙整了在 `colab-model-station` 上部署各類深度學習模型與網路穿透通道時常見之異常現象、根本原因剖析（Root Cause Analysis）與標準修復程序。

---

## 1. ComfyUI 網頁介面無法進入或 Logo 無限旋轉加載

### 異常現象：
透過 Tailscale 或公網通道連線至 ComfyUI 服務時：
- 畫面停留在 ComfyUI Splash Logo 且持續旋轉，工作流節點畫布永遠無法載入。
- 介面閃現後隨即斷開，顯示「Reconnecting...」或連線中斷錯誤。
- 瀏覽器開發者工具（F12）Network 標籤顯示 `/ws?clientId=...` 或 `/object_info` 請求處於 Pending 或失敗狀態。

### 根本原因剖析：
1. **本機回環監聽限制（Localhost Binding）**：
   若 ComfyUI 啟動時綁定 `--listen 127.0.0.1`，作業系統 socket 會拒絕任何非本地回環介面的外部封包（包括 Tailscale 虛擬 IP 或 Cloudflare 反向代理），引發 `ECONNREFUSED`。
2. **Layer 4 與 Layer 7 代理層級不匹配**：
   若使用 `tailscale serve --bg --tcp 8188 8188`，所建立的是 Layer 4 原始 TCP 轉發。在 Google Colab 之使用者空間網路（Userspace Networking）模式下，原始 TCP 轉發無法正確處理 ComfyUI 前端（`api.js`）所需的 HTTP/1.1 `Upgrade: websocket` 協定握手。
3. **Google Cloud UDP 頻寬節流與 NAT 抖動**：
   Google Colab 容器環境會週期性對對外 UDP 封包進行節流。當 Tailscale 的 WireGuard P2P 隧道中斷（記錄到 `netcheck: UDP is blocked, trying HTTPS`）時，延遲會急遽上升至 2 ~ 5 秒，導致長連線 WebSocket 逾時斷開。

### 標準修復與因應策略：

1. **確認監聽位址與 CORS 設定**：
   確認 ComfyUI 啟動參數包含 `--listen 0.0.0.0`、`--enable-cors-header "*"` 與 `--preview-method auto`（已於 [`engines/comfyui_engine/runner.py`](file:///content/colab-inference-node/engines/comfyui_engine/runner.py) 預設配置）：
   ```bash
   bash engine.sh comfyui restart
   ```
2. **為 Tailscale 配置 Layer 7 HTTP 反向代理**：
   請一律採用 `--http` 模式取代 `--tcp` 轉發：
   ```bash
   tailscale serve reset
   tailscale serve --bg --http=8188 8188
   ```
3. **部署高穩定度 Cloudflare 穿透通道**：
   針對前端資源較重且仰賴即時 WebSocket 的應用，Cloudflare Tunnel 走標準出站 HTTPS/2 與 QUIC 協定，不受 Google Cloud UDP 節流影響：
   ```bash
   bash engine.sh tunnel cloudflare up 8188
   ```
4. **使用 Colab 筆記本官方原生代理**：
   在 Google Colab 筆記本內執行以下程式碼，直接透過 Google 內部 Jupyter 伺服器進行無延遲代理：
   ```python
   from google.colab.output import serve_kernel_port_as_window
   serve_kernel_port_as_window(8188, anchor_text="開啟 ComfyUI 視覺化介面")
   ```

---

## 2. Tailscale 連線斷續與 UDP 掉包異常

### 異常現象：
`tailscale ping <node-ip>` 延遲超過 2,000 毫秒，或 `tailscaled.log` 出現：
```text
netcheck: UDP is blocked, trying HTTPS
NetInfo{varies=false ipv6=false ipv6os=true udp=false ...}
```

### 根本原因剖析：
Google Cloud 防火牆針對未建立長連線的 NAT 連線追蹤表設有嚴格的逾時機制（通常為 30 ~ 60 秒）。當隧道閒置時，NAT 表項被清空，導致 WireGuard UDP 封包遺失，直到 Tailscale 退回至加密中繼伺服器（DERP）。

### 解決方案：
1. **發送持續 Ping 維持 NAT 打洞**：
   從本地工作站向 Colab 節點發送保活封包：
   ```bash
   tailscale ping 100.89.217.54
   ```
2. **確認 DERP 中繼節點狀態**：
   ```bash
   tailscale netcheck
   tailscale status
   ```
3. **改採 Cloudflare Tunnel 連線網頁介面**：
   若本地網段或雲端防火牆阻斷 P2P UDP，建議將網頁應用流量切換至 Cloudflare Quick Tunnel。

---

## 3. 顯示卡記憶體耗盡 (CUDA OOM) 與引擎衝突

### 異常現象：
```text
torch.cuda.OutOfMemoryError: CUDA out of memory. Tried to allocate X GiB...
```

### 根本原因剖析：
多個推論服務（如 Diffusers FLUX.1 與 vLLM 或 ComfyUI）同時佔用 GPU。以 FLUX.1 [dev] 為例，原生 BF16 精度需佔用約 33 GB VRAM；若未先終止舊服務即啟動大型語言模型，將超出單卡承載上限。

### 解決方案：
1. **排查佔用顯存之行程**：
   ```bash
   bash engine.sh status
   fuser -v /dev/nvidia*
   ```
2. **正常釋放先前之推論服務**：
   ```bash
   bash engine.sh diffusers stop
   bash engine.sh vllm stop
   bash engine.sh comfyui stop
   ```
3. **依硬體規格套用量化或卸載策略**：
   - 在 NVIDIA L4 (24GB) 上：
     ```bash
     bash engine.sh diffusers start --model "black-forest-labs/FLUX.1-schnell" --precision fp8
     ```
   - 在 NVIDIA T4 (16GB) 上：
     ```bash
     bash engine.sh diffusers start --model "cyberdelia/CyberRealisticXL" --precision fp16
     ```

---

## 4. 連接埠衝突 (`Address already in use`)

### 異常現象：
```text
OSError: [Errno 98] Address already in use: '0.0.0.0:8000'
```

### 根本原因剖析：
先前非正常中斷之 Python 進程仍殘留於後台，持續霸佔網路監聽埠口。

### 解決方案：
1. 查詢佔用該連接埠之行程識別碼（PID）：
   ```bash
   lsof -i :8000
   # 或
   ss -tlpn | grep 8000
   ```
2. 強制終止殘留進程：
   ```bash
   fuser -k 8000/tcp
   ```
3. 透過 [`engine.sh`](file:///content/colab-inference-node/engine.sh) 重新啟動目標服務：
   ```bash
   bash engine.sh diffusers start
   ```

---

## 5. Hugging Face 權限驗證與授權模型存取失敗

### 異常現象：
```text
GatedRepoError: Access to model black-forest-labs/FLUX.1-dev is restricted.
HTTP 401 Unauthorized / HTTP 403 Forbidden
```

### 根本原因剖析：
目標模型屬於門禁授權模型（例如 `black-forest-labs/FLUX.1-dev`），尚未於 Hugging Face 官網簽署許可協議，或是未配置 `HF_TOKEN` 存取憑證。

### 解決方案：
1. 前往 Hugging Face 模型專頁（例如 [FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)），登入並點擊 **Agree and access repository**。
2. 將存取權杖新增至 Google Colab Secrets，鍵名為 `HF_TOKEN`。
3. 若於命令列操作，設定環境變數或寫入 `.env`：
   ```bash
   echo "HF_TOKEN=hf_your_actual_token_here" >> .env
   export HF_TOKEN="hf_your_actual_token_here"
   ```

---

## 6. 防止背景扣點與實體銷毀機制 (Teardown)

### 異常現象：
瀏覽器分頁已關閉，但 Google Colab 雲端計算單元仍持續計費扣除。

### 根本原因剖析：
關閉瀏覽器分頁並不會中斷 Colab 虛擬機運作。後台核心會持續運行直到達到閒置上限或最長租用時間。

### 解決方案：
1. **確認閒置守護行程（Idle Watchdog）已啟動**：
   ```bash
   bash engine.sh watchdog start --timeout 1800
   ```
   守護行程每分鐘檢查推論連接埠流量，若連續 30 分鐘無請求，將自動呼叫 `runtime.unassign()` 銷毀實例。
2. **手動執行立即銷毀解除計費**：
   ```bash
   bash engine.sh teardown
   ```
   或於 Python 單元格中直接執行：
   ```python
   from google.colab import runtime
   runtime.unassign()
   ```
