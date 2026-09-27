# LLM 語言模型引擎（vLLM 與 Ollama）

> **語言**: [English](LLM-Engine) · **繁體中文**

**LLM 語言模型引擎**提供高吞吐量的大型語言模型推論與 OpenAI 相容的 API 服務。本系統整合了兩種互補的執行後端：

1. **vLLM 引擎**（監聽 8000 埠）：基於 PagedAttention 與連續批次處理（Continuous Batching）的高併發伺服器，專為企業級 GPU 上的 AWQ、GPTQ 量化與 BF16 精度推論進行極致優化。
2. **Ollama 引擎**（監聽 11434 埠）：輕量、高彈性的 GGUF 執行引擎，適合快速原型驗證、本地模型切換與即時測試。

---

## 1. Ollama 守護進程操作

### 1.1 服務生命週期管理
透過 `engine.sh` 管理 Ollama 服務：

```bash
# 自動安裝 Ollama 二進位執行檔（若尚未安裝）
bash engine.sh setup ollama

# 於 11434 埠啟動守護進程
bash engine.sh ollama start

# 檢查服務運行狀態
bash engine.sh ollama status

# 停止服務並完全釋放 GPU 顯存
bash engine.sh ollama stop
```

### 1.2 模型下載與管理
在 Ollama 中拉取與檢視模型：

```bash
# 下載 Qwen2.5-Coder 7B（專精代碼生成之主力模型）
bash engine.sh ollama pull "qwen2.5-coder:7b"

# 下載 DeepSeek-R1 8B（專精數學與邏輯深度思考之模型）
bash engine.sh ollama pull "deepseek-r1:8b"

# 下載 Qwen2.5-Coder 32B（適用於 A100-80G 之旗艦大模型）
bash engine.sh ollama pull "qwen2.5-coder:32b"

# 列出目前本機已下載之模型清單
bash engine.sh ollama list
```

### 1.3 命令列互動交談與吞吐量基準測試
從終端直接進行模型對話與性能評測：

```bash
# 啟動命令列互動式串流對話 Shell
python3 tools/chat.py --endpoint "http://127.0.0.1:11434" --model "qwen2.5-coder:7b"

# 測量首字延遲 (Time-To-First-Token, TTFT) 與每秒輸出 Token 吞吐量
python3 tools/token_benchmark.py --endpoint "http://127.0.0.1:11434" --model "qwen2.5-coder:7b"
```

---

## 2. vLLM 高併發推論服務

vLLM 在 8000 埠提供標準 OpenAI 相容 `/v1` 端點，支援 PagedAttention 與動態批次處理：

```bash
# 1. 安裝 vLLM 專用依賴套件
bash engine.sh setup vllm

# 2. 啟動 vLLM 服務（掛載 Qwen2.5-Coder-7B-Instruct-AWQ）
bash engine.sh vllm start --model "Qwen/Qwen2.5-Coder-7B-Instruct-AWQ" --max-len 8192 --gpu-util 0.90

# 3. 檢查 vLLM 運行狀態
bash engine.sh vllm status

# 4. 追蹤即時推論日誌
bash engine.sh vllm logs -f

# 5. 停止 vLLM 服務
bash engine.sh vllm stop
```

---

## 3. OpenAI 相容 API 規格

無論是 vLLM（8000 埠）還是 Ollama（11434 埠），均提供與 OpenAI 格式完全相容的介面。

### 非串流完整生成 (Non-Streaming)
```bash
curl -s http://127.0.0.1:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer token" \
  -d '{
    "model": "qwen2.5-coder:7b",
    "messages": [
      {"role": "system", "content": "You are a professional Python engineer."},
      {"role": "user", "content": "Write a quicksort function in Python."}
    ],
    "temperature": 0.2
  }' | jq .choices[0].message.content
```

### 即時 Token 串流傳輸 (Streaming)
```bash
curl -N http://127.0.0.1:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer token" \
  -d '{
    "model": "qwen2.5-coder:7b",
    "messages": [{"role": "user", "content": "Count from 1 to 5."}],
    "stream": true
  }'
```

---

## 4. 自動化診斷測試

執行自動化診斷套件 [`tools/test_llm.py`](file:///content/colab-inference-node/tools/test_llm.py)，驗證端點探索、非串流回覆與串流分塊傳輸：

```bash
python3 tools/test_llm.py --endpoint "http://127.0.0.1:11434" --model "qwen2.5-coder:7b"
```
測試輸出：
```
================================================================================
Colab Model Station - LLM Test Suite running against http://127.0.0.1:11434
================================================================================
[TEST] 1. Verifying /v1/models endpoint...
  [PASS] Models endpoint responsive. Discovered 1 model(s): ['qwen2.5-coder:7b']
[TEST] 2. Verifying /v1/chat/completions (non-streaming, model: qwen2.5-coder:7b)...
  [PASS] Chat response received in 4.23s: 'PONG'
[TEST] 3. Verifying /v1/chat/completions (streaming, model: qwen2.5-coder:7b)...
  [PASS] Streaming verified (9 chunks in 0.10s): '1 2 3 4 5'
================================================================================
ALL LLM TESTS PASSED SUCCESSFULLY.
================================================================================
```
