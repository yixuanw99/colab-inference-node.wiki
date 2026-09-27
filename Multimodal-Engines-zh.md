# 多模態推論引擎群（VLM, Audio, Embedding, Video）

> **語言**: [English](Multimodal-Engines) · **繁體中文**

`colab-model-station` 具備統一且達到生產級別的推論引擎群，涵蓋 **視覺語言模型（VLM）**、**語音 AI（Audio）**、**密集向量嵌入與重排（Embedding & Reranking）** 與 **視訊擴散生成（Video Diffusion）**。

所有模組均遵循 [`engines/base.py`](file:///content/colab-inference-node/engines/base.py) 定義之標準抽象協定，底層具備 GPU 張量加速、FP16/BF16 混合精度，並在 NVIDIA Ampere/Hopper 架構（A100、H100、L4）上預設啟用 TF32 加速。

---

## 1. 視覺語言模型引擎 (VLM)

VLM 引擎支援視覺問答（VQA）、高精細度光學文字辨識（OCR）、視覺文檔推理與圖表解析，採用 **Qwen2-VL** 模型系列（`Qwen/Qwen2-VL-7B-Instruct` 與 `Qwen/Qwen2-VL-2B-Instruct`）。

### 1.1 架構與實作
- **原始碼路徑**：[`engines/vlm_engine/interface.py`](file:///content/colab-inference-node/engines/vlm_engine/interface.py)
- **基礎抽象介面**：`VLMEngineInterface`
- **支援輸入格式**：圖像本機路徑（JPEG, PNG, WebP）、PIL Image 物件或 Base64 編碼字串。

### 1.2 Python API 調用範例

```python
from engines.vlm_engine.interface import VLMEngine

# 初始化引擎
engine = VLMEngine()
engine.initialize()

# 載入模型（於 A100 環境中自動配置 bfloat16 精度）
engine.load_model(model_id="Qwen/Qwen2-VL-7B-Instruct")

# 執行視覺推理問答
res = engine.analyze_visual(
    image_input="path/to/diagram.png",
    prompt="請詳細解釋這張架構圖中的各模組互動關係。",
    max_new_tokens=512
)
print("推理回覆:", res["response"])

# 結構化文件 OCR 擷取
doc = engine.parse_document(
    document_path="path/to/invoice.png",
    prompt="請讀取並以 JSON 格式提取此發票的號碼、日期與所有明細項目。"
)
print("提取數據:", doc["response"])

# 釋放 GPU 顯存
engine.unload_model()
```

### 1.3 自動化驗證套件
於 GPU 環境中執行測試驗證：
```bash
python3 tools/test_vlm.py
```
此測試會動態合成測試圖形、驗證視覺問答與 OCR 提取準確度，並輸出端到端推論耗時。

---

## 2. 語音 AI 辨識引擎 (ASR)

語音 AI 引擎提供高效能語音轉文字（Speech-to-Text）與音訊切片分析，採用 OpenAI **Whisper** 模型系列（`openai/whisper-large-v3`、`openai/whisper-tiny`）。

### 2.1 架構與實作
- **原始碼路徑**：[`engines/audio_engine/interface.py`](file:///content/colab-inference-node/engines/audio_engine/interface.py)
- **基礎抽象介面**：`AudioEngineInterface`
- **推論管線**：基於 Hugging Face `automatic-speech-recognition`，具備 GPU 張量運算與 30 秒自動切片滑動視窗（Chunking），精確回傳時間戳記。

### 2.2 Python API 調用範例

```python
from engines.audio_engine.interface import AudioEngine

# 初始化並載入模型
engine = AudioEngine()
engine.initialize()
engine.load_model(model_id="openai/whisper-large-v3")

# 轉譯音訊檔案
result = engine.transcribe(
    audio_path="speech_sample.wav",
    return_timestamps=True
)

print("完整逐字稿:", result["text"])
for chunk in result.get("chunks", []):
    print(f"[{chunk['timestamp'][0]}s - {chunk['timestamp'][1]}s]: {chunk['text']}")

engine.unload_model()
```

### 2.3 自動化驗證套件
於終端執行音訊辨識基準測試：
```bash
python3 tools/test_audio.py
```

---

## 3. 密集向量嵌入與重排引擎 (Embedding & Reranker)

提供高維語義向量嵌入計算與多文檔交叉比對重排，支援 **BGE-M3**（`BAAI/bge-m3`）與 **MiniLM**（`sentence-transformers/all-MiniLM-L6-v2`）。

### 3.1 架構與實作
- **原始碼路徑**：[`engines/embedding_engine/interface.py`](file:///content/colab-inference-node/engines/embedding_engine/interface.py)
- **基礎抽象介面**：`EmbeddingEngineInterface`
- **池化與正規化**：Attention-mask Mean Pooling 結合 L2 正則化，產出適用於餘弦相似度（Cosine Similarity）檢索之單位向量。
- **推論吞吐量**：在 NVIDIA A100-80GB 上達到每秒超過 8,000 句子。

### 3.2 Python API 調用範例

```python
from engines.embedding_engine.interface import EmbeddingEngine

engine = EmbeddingEngine()
engine.initialize()
engine.load_model("BAAI/bge-m3")

# 計算高維語義向量
texts = [
    "人工智慧徹底改變了深度學習推論服務的架構模式。",
    "烘焙歐式酸種麵包需要麵粉、水與優質酵母菌群。"
]
vectors = engine.embed(texts)
print(f"已產出 {len(vectors)} 組向量，維度大小: {len(vectors[0])}")

# 語義關聯重排 (Semantic Reranking)
query = "如何在 GPU 上加速執行神經網路推論？"
corpus = [
    "透過 CUDA 與 TensorRT 進行 GPU 硬體加速可大幅提升深度學習推論速度。",
    "夏季種植有機番茄需要充足日照與適度排水控制。",
    "PyTorch 與 vLLM 透過連續批次優化模型服務管線。"
]
ranked = engine.rerank(query=query, documents=corpus)
for item in ranked:
    print(f"排名第 {item['rank']} 名: 相似度評分 {item['score']:.4f} -> {item['document']}")

engine.unload_model()
```

### 3.3 自動化驗證套件
執行向量嵌入與重排診斷測試：
```bash
python3 tools/test_embedding.py
```

---

## 4. 視訊生成擴散引擎 (Video Diffusion)

視訊擴散引擎提供文字生成視訊（Text-to-Video）推論，採用清華大學開源之 **CogVideoX** 模型架構（`THUDM/CogVideoX-2b`、`THUDM/CogVideoX-5b`）。

### 4.1 架構與實作
- **原始碼路徑**：[`engines/video_engine/interface.py`](file:///content/colab-inference-node/engines/video_engine/interface.py)
- **基礎抽象介面**：`VideoEngineInterface`
- **依賴庫**：`diffusers.CogVideoXPipeline`，支援 `torch.bfloat16` 運算與 `imageio` MP4 編碼匯出。

### 4.2 Python API 調用範例

```python
from engines.video_engine.interface import VideoEngine

engine = VideoEngine(output_dir="logs/outputs")
engine.initialize()
engine.load_model("THUDM/CogVideoX-2b", precision="bfloat16")

# 執行視訊畫格生成
result = engine.generate_video(
    prompt="A drone shot flying over a futuristic city at sunset, 4k cinematic",
    num_frames=49,
    guidance_scale=6.0,
    num_inference_steps=50
)

print(f"視訊成果已儲存至: {result['output_path']}")
print(f"總生成耗時: {result['duration_s']:.2f} 秒")
engine.unload_model()
```

### 4.3 自動化驗證套件
執行視訊生成測試：
```bash
python3 tools/test_video.py
```

---

## 5. 模型目錄索引

所有多模態模型均已登錄於 [`configs/models.json`](file:///content/colab-inference-node/configs/models.json)。可透過命令列檢視目錄：

```bash
bash engine.sh catalog
```
