# 閒置守護進程與算力成本防護

> **語言**: [English](Watchdog-and-Cost-Control) · **繁體中文**

Google Colab 雲端運算執行個體（尤其是 NVIDIA A100 SXM4 80GB 等高階 GPU 節點）只要處於指派連線狀態，便會以每小時為單位持續扣除付費算力單元（Compute Units, CU）。

關閉瀏覽器分頁或蓋上筆電螢幕**並不會**終止 Colab 虛擬機的計費；它會在 Google 伺服器端持續無頭運行直至達到最大連線時限（通常長達 12 到 24 小時），這可能在一夜之間耗盡數百個算力點數。

`colab-model-station` 內建自動化閒置守護進程（Idle Watchdog）與程式化虛擬機解除指派（VM Unassign）機制，確保無推論負載時自動關機，杜絕任何算力浪費。

---

## 1. 閒置守護進程運作原理

守護進程（[`scripts/idle_watchdog.py`](file:///content/colab-inference-node/scripts/idle_watchdog.py)）以分離式後台服務形態與各推論引擎共同運行。

```
+--------------------------------------------------------------------------------+
| Google Colab GPU 執行環境                                                      |
|                                                                                |
|  +--------------------+         HTTP GET /v1/metrics          +-------------+  |
|  | 推論伺服器         | <------------------------------------ | 閒置守護    |  |
|  | (Diffusers / vLLM) | --------[ {"idle_seconds": 1820} ]--> | Watchdog    |  |
|  +--------------------+                                       +------+------+  |
|                                                                      |         |
|                                         達到閒置超時臨界值           |         |
|                                         (idle_seconds >= timeout)    v         |
|                                                          +-------------------+ |
|                                                          | runtime.unassign()| |
|                                                          +-------------------+ |
|                                                                      |         |
|                                                                      v         |
|                                                     [ VM 即刻釋放並停止計費 ]  |
+--------------------------------------------------------------------------------+
```

### 關鍵安全防護機制：
1. **心跳指標輪詢**：每 30 秒向推論引擎的 `/v1/metrics` 端點發送健康請求，讀取 `idle_seconds`。每次收到推論任務時，此計時器會重設為 `0.0`。
2. **無活動超時判定**：當 `idle_seconds >= timeout`（預設為 1800 秒 / 30 分鐘）時，守護進程寫入警報日誌並觸發 VM 銷毀解約。
3. **引擎崩潰熔斷保護**：若推論伺服器連續 10 次輪詢失敗（達 5 分鐘無回應），守護進程判定推論進程已異常崩潰或假死，將立即解約 VM，防止無效佔用機器扣點。
4. **原生 Colab 釋放協定**：調用 Google Colab 原生 Python API：
   ```python
   from google.colab import runtime
   runtime.unassign()
   ```
   此方法會立即釋放虛擬機資源並停止運算單元計費。

---

## 2. CLI 常用操作

### 2.1 啟動守護進程
```bash
# 以預設 30 分鐘（1800 秒）超時門檻啟動
bash engine.sh watchdog start

# 以自訂 15 分鐘（900 秒）超時門檻啟動
bash engine.sh watchdog start --timeout 900
```

### 2.2 檢查運行狀態與稽核日誌
```bash
# 檢查守護進程是否存活
bash engine.sh watchdog status

# 即時追蹤守護日誌
bash engine.sh watchdog logs -f
```

稽核日誌輸出範例：
```
[2026-09-27 18:15:30] [WATCHDOG] Started monitoring. Port: 8000, Idle Timeout: 1800s, Poll Interval: 30s
[2026-09-27 18:16:00] [WATCHDOG] Heartbeat: Service running | Idle: 30.2s / 1800s
[2026-09-27 18:16:30] [WATCHDOG] Heartbeat: Service running | Idle: 60.3s / 1800s
[2026-09-27 18:25:00] [WATCHDOG] Heartbeat: Service running | Idle: 12.1s / 1800s (Reset by client request)
...
[2026-09-27 18:55:00] [WATCHDOG] ALERT: Triggering runtime teardown due to: Idle time exceeded threshold (1800.5s >= 1800s)
[2026-09-27 18:55:01] [WATCHDOG] Colab runtime unassigned successfully.
```

### 2.3 停止守護進程
```bash
bash engine.sh watchdog stop
```

### 2.4 手動即時釋放 VM（Teardown）
若使用完畢需立即銷毀 Colab 執行個體以節省點數：
```bash
bash engine.sh teardown
```

---

## 3. 本地工作站調度控制 (`station_ctl.py`)

在本地開發機透過 Google Colab CLI (`google-colab-cli`) 進行遠端節點管理時，可直接透過終端查詢狀態或下達關機指令：

```bash
# 查詢遠端節點健康狀態
python3 tools/station_ctl.py status

# 從本地直接觸發遠端節點關機解約
python3 tools/station_ctl.py stop
```

---

## 4. 算力成本最佳化指南

在 Google Colab 付費帳戶中獲得最大算力效益的建議：

1. **選擇合適的運算精度**：
   - FLUX.1 模型在不需要全精度時可選用 FP8 (`--precision fp8`) 或 NF4，顯存需求降至 16-24 GB，可在 T4/L4/V100 等經濟型環境順暢運行。
   - LLM 模型優先選用 4-bit 量化（如 AWQ 或 Ollama GGUF 格式）。

2. **務必啟動 Watchdog 守護進程**：
   - 無論使用英文版部署筆記本（[`colab_station.ipynb`](file:///content/colab-inference-node/colab_station.ipynb)）或中文版（[`colab_station-zh.ipynb`](file:///content/colab-inference-node/colab_station-zh.ipynb)），請確保點擊執行 **Step 7: 啟動閒置守護進程**。

3. **模型權重按需預取**：
   - 透過 [`scripts/cache_manager.py`](file:///content/colab-inference-node/scripts/cache_manager.py) 僅預取當前任務所需模型，避免下載過多未使用的龐大權重耗盡磁碟空間。
