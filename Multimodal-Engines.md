# Multimodal Inference Engines

> **Language**: **English** · [繁體中文](Multimodal-Engines-zh)

`colab-model-station` includes unified, production-ready inference engines for **Vision-Language Models (VLM)**, **Audio AI**, **Dense Vector Embeddings & Reranking**, and **Video Diffusion**.

All engines adhere to abstract contracts defined in [`engines/base.py`](file:///content/colab-inference-node/engines/base.py) with GPU-accelerated backends, FP16/BF16 mixed precision, and TF32 enabled by default on NVIDIA Ampere/Hopper architectures (A100, H100, L4).

---

## 1. Vision-Language Engine (VLM)

The VLM engine enables visual question answering, optical character recognition (OCR), visual document reasoning, and chart parsing using the **Qwen2-VL** model family (`Qwen/Qwen2-VL-7B-Instruct` and `Qwen/Qwen2-VL-2B-Instruct`).

### 1.1 Architecture & Implementation
- **Source Module**: [`engines/vlm_engine/interface.py`](file:///content/colab-inference-node/engines/vlm_engine/interface.py)
- **Base Interface**: `VLMEngineInterface`
- **Supported Formats**: Image file path (JPEG, PNG, WebP), PIL Image instance, or Base64 data string.

### 1.2 Python API Usage

```python
from engines.vlm_engine.interface import VLMEngine

# Initialize engine
engine = VLMEngine()
engine.initialize()

# Load model (automatically loads in bfloat16 on A100)
engine.load_model(model_id="Qwen/Qwen2-VL-7B-Instruct")

# Perform visual reasoning
res = engine.analyze_visual(
    image_input="path/to/diagram.png",
    prompt="Explain the architecture shown in this diagram.",
    max_new_tokens=512
)
print("Response:", res["response"])

# Structured document OCR
doc = engine.parse_document(
    document_path="path/to/invoice.png",
    prompt="Extract the invoice number, date, and line items in JSON format."
)
print("Extracted Data:", doc["response"])

# Unload to free VRAM
engine.unload_model()
```

### 1.3 Automated Verification Suite
Run the test suite on your GPU runtime:
```bash
python3 tools/test_vlm.py
```
This tests synthetic image generation, visual QA, OCR text extraction, and measures latency.

---

## 2. Audio AI Engine (ASR)

The Audio AI engine provides speech-to-text transcription and audio analysis using OpenAI's **Whisper** model series (`openai/whisper-large-v3`, `openai/whisper-tiny`).

### 2.1 Architecture & Implementation
- **Source Module**: [`engines/audio_engine/interface.py`](file:///content/colab-inference-node/engines/audio_engine/interface.py)
- **Base Interface**: `AudioEngineInterface`
- **Pipeline**: Hugging Face `automatic-speech-recognition` with GPU tensor execution and automatic chunking (30s windows with timestamp return).

### 2.2 Python API Usage

```python
from engines.audio_engine.interface import AudioEngine

# Initialize and load model
engine = AudioEngine()
engine.initialize()
engine.load_model(model_id="openai/whisper-large-v3")

# Transcribe audio file
result = engine.transcribe(
    audio_path="speech_sample.wav",
    return_timestamps=True
)

print("Transcription:", result["text"])
for chunk in result.get("chunks", []):
    print(f"[{chunk['timestamp'][0]}s - {chunk['timestamp'][1]}s]: {chunk['text']}")

engine.unload_model()
```

### 2.3 Automated Verification Suite
Run the audio benchmark on your GPU runtime:
```bash
python3 tools/test_audio.py
```
The test suite generates a test sine-wave audio file, verifies pipeline loading, chunk generation, and transcribes audio on the GPU.

---

## 3. Embedding & Reranker Engine

The Embedding engine provides dense semantic embeddings and cross-document similarity ranking using models such as **BGE-M3** (`BAAI/bge-m3`) and **MiniLM** (`sentence-transformers/all-MiniLM-L6-v2`).

### 3.1 Architecture & Implementation
- **Source Module**: [`engines/embedding_engine/interface.py`](file:///content/colab-inference-node/engines/embedding_engine/interface.py)
- **Base Interface**: `EmbeddingEngineInterface`
- **Normalization**: Attention-masked mean pooling followed by L2 normalization for cosine similarity search.
- **Throughput**: >8,000 sentences/second on NVIDIA A100-80GB.

### 3.2 Python API Usage

```python
from engines.embedding_engine.interface import EmbeddingEngine

engine = EmbeddingEngine()
engine.initialize()
engine.load_model("BAAI/bge-m3")

# Compute dense embeddings
texts = [
    "Artificial intelligence revolutionizes deep learning inference.",
    "Baking sourdough bread requires flour, water, and yeast."
]
vectors = engine.embed(texts)
print(f"Generated {len(vectors)} vectors with dimension {len(vectors[0])}")

# Semantic Reranking
query = "How to run neural networks on GPU?"
corpus = [
    "GPU acceleration with CUDA enables fast deep learning inference.",
    "Gardening tips for growing organic tomatoes in summer.",
    "PyTorch and TensorRT optimize model serving pipelines."
]
ranked = engine.rerank(query=query, documents=corpus)
for item in ranked:
    print(f"Rank {item['rank']}: Score {item['score']:.4f} -> {item['document']}")

engine.unload_model()
```

### 3.3 Automated Verification Suite
Run the embedding and reranking verification suite:
```bash
python3 tools/test_embedding.py
```

---

## 4. Video Diffusion Engine

The Video Diffusion engine provides high-resolution text-to-video generation using Tsinghua's **CogVideoX** model family (`THUDM/CogVideoX-2b`, `THUDM/CogVideoX-5b`).

### 4.1 Architecture & Implementation
- **Source Module**: [`engines/video_engine/interface.py`](file:///content/colab-inference-node/engines/video_engine/interface.py)
- **Base Interface**: `VideoEngineInterface`
- **Backing Library**: `diffusers.CogVideoXPipeline` with MP4 video export via `imageio` and `torch.bfloat16`.

### 4.2 Python API Usage

```python
from engines.video_engine.interface import VideoEngine

engine = VideoEngine(output_dir="logs/outputs")
engine.initialize()
engine.load_model("THUDM/CogVideoX-2b", precision="bfloat16")

# Generate video frames
result = engine.generate_video(
    prompt="A drone shot flying over a futuristic city at sunset, 4k cinematic",
    num_frames=49,
    guidance_scale=6.0,
    num_inference_steps=50
)

print(f"Video saved to: {result['output_path']}")
print(f"Generation duration: {result['duration_s']:.2f}s")
engine.unload_model()
```

### 4.3 Automated Verification Suite
Run the video diffusion test:
```bash
python3 tools/test_video.py
```

---

## 5. Model Catalog Reference

All multimodal models are indexed in [`configs/models.json`](file:///content/colab-inference-node/configs/models.json). You can list and inspect registered models directly from the CLI:

```bash
bash engine.sh catalog
```
