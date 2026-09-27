# LLM Engine (vLLM & Ollama)

> **Language**: **English** · [繁體中文](LLM-Engine-zh)

The **LLM Engine** provides high-throughput Large Language Model inference and OpenAI-compatible API serving. It integrates two distinct runtime backends:

1. **vLLM Engine** (Port 8000): High-throughput PagedAttention server optimized for AWQ, GPTQ, and BF16 execution on enterprise GPUs.
2. **Ollama Engine** (Port 11434): Lightweight, fast GGUF execution engine for rapid prototyping and local LLM serving.

---

## 1. Ollama Daemon Operation

### 1.1 Service Lifecycle
Manage the Ollama daemon via `engine.sh`:

```bash
# Bootstrap Ollama binary (if not already installed)
bash engine.sh setup ollama

# Start daemon on port 11434
bash engine.sh ollama start

# Check service status
bash engine.sh ollama status

# Stop daemon and release VRAM
bash engine.sh ollama stop
```

### 1.2 Model Management
Pull and list models in Ollama:

```bash
# Pull Qwen2.5-Coder 7B (Optimal coding model)
bash engine.sh ollama pull "qwen2.5-coder:7b"

# Pull DeepSeek-R1 8B (Reasoning model)
bash engine.sh ollama pull "deepseek-r1:8b"

# Pull Qwen2.5-Coder 32B (Large coding model for A100)
bash engine.sh ollama pull "qwen2.5-coder:32b"

# List downloaded models
bash engine.sh ollama list
```

### 1.3 Interactive CLI Chat & Benchmarking
Interact with the model directly from the command line:

```bash
# Launch interactive streaming chat shell
python3 tools/chat.py --endpoint "http://127.0.0.1:11434" --model "qwen2.5-coder:7b"

# Measure Time-To-First-Token (TTFT) and token throughput
python3 tools/token_benchmark.py --endpoint "http://127.0.0.1:11434" --model "qwen2.5-coder:7b"
```

---

## 2. vLLM High-Throughput Serving

vLLM provides an OpenAI-compatible `/v1` endpoint on port 8000 with continuous batching and PagedAttention:

```bash
# 1. Install vLLM dependencies
bash engine.sh setup vllm

# 2. Start vLLM with Qwen2.5-Coder-7B-Instruct
bash engine.sh vllm start --model "Qwen/Qwen2.5-Coder-7B-Instruct-AWQ" --max-len 8192 --gpu-util 0.90

# 3. Check vLLM status
bash engine.sh vllm status

# 4. View live logs
bash engine.sh vllm logs -f

# 5. Stop vLLM
bash engine.sh vllm stop
```

---

## 3. OpenAI-Compatible API Usage

Both vLLM (port 8000) and Ollama (port 11434) expose standard OpenAI-compatible endpoints.

### Non-Streaming Completion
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

### Streaming Tokens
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

## 4. Automated Testing

Run the automated diagnostic suite [`tools/test_llm.py`](file:///content/colab-inference-node/tools/test_llm.py) to verify endpoint discovery, non-streaming completions, and streaming chunks:

```bash
python3 tools/test_llm.py --endpoint "http://127.0.0.1:11434" --model "qwen2.5-coder:7b"
```
Output:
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
