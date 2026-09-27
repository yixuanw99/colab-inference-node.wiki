# Diffusers Engine (FLUX & SDXL)

> **Language**: **English** · [繁體中文](Diffusers-Engine-zh)

The **Diffusers Engine** provides a high-performance, headless FastAPI service on port 8000 for image generation using state-of-the-art flow transformers (**FLUX.1-dev**, **FLUX.1-schnell**) and latent diffusion (**SDXL 1.0**, **CyberRealistic XL**), featuring zero-downtime dynamic LoRA hot-swapping.

---

## 1. Quick Start

### Starting the Service
Start the engine using `engine.sh` with your desired model and precision:

```bash
# 1. Start Official FLUX.1 [dev] (12B Flow Transformer in BF16)
bash engine.sh diffusers start --model "black-forest-labs/FLUX.1-dev" --precision bf16

# 2. Start FLUX.1 [schnell] (4-step fast generation)
bash engine.sh diffusers start --model "black-forest-labs/FLUX.1-schnell" --precision fp8

# 3. Start Stable Diffusion XL Base 1.0
bash engine.sh diffusers start --model "stabilityai/stable-diffusion-xl-base-1.0" --precision fp16

# 4. Start CyberRealistic XL (Photorealistic SDXL fine-tune)
bash engine.sh diffusers start --model "cyberdelia/CyberRealisticXL" --precision fp16
```

### Checking Service Health
```bash
bash engine.sh diffusers status
```
Output:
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

### Stopping the Service
```bash
bash engine.sh diffusers stop
```

---

## 2. Dynamic LoRA Management

The engine allows mounting, scaling, and detaching LoRA adapters dynamically at runtime **without unloading the base model or restarting the daemon**.

### Step 1: Mount a LoRA Adapter
Send a `POST` request to `/v1/loras/load`:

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
Response:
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

### Step 2: Inspect Active LoRAs
```bash
curl -s http://127.0.0.1:8000/v1/loras | jq .
```

### Step 3: Generate with LoRA Active
Use the CLI client [`tools/generate.py`](file:///content/colab-inference-node/tools/generate.py):

```bash
# FLUX.1 [dev] with Realism LoRA
python3 tools/generate.py \
  --prompt "Close-up cinematic photorealistic portrait of an elderly watchmaker with intricate weathered hands repairing a mechanical watch in warm ambient workshop lighting, 8k, ultra-detailed skin textures" \
  --lora realism \
  --lora-weight 0.85 \
  --steps 25 \
  --guidance 3.5 \
  --output /content/colab-inference-node/output_flux.png

# SDXL with Custom LoRA
python3 tools/generate.py \
  --prompt "ikea instructions manual for an electric sports car, technical blueprint line art" \
  --lora ikea \
  --lora-weight 0.90 \
  --steps 20 \
  --guidance 7.5 \
  --output /content/colab-inference-node/output_sdxl.png
```

### Step 4: Detach a LoRA Adapter
```bash
curl -s -X POST http://127.0.0.1:8000/v1/loras/unload \
  -H "Content-Type: application/json" \
  -d '{"adapter_name": "realism"}'
```

---

## 3. REST API Reference

The Diffusers server exposes standard REST endpoints compatible with OpenAI image generation specifications:

### `GET /health`
Returns system status, active model, GPU VRAM metrics, and idle watchdog timing.

### `GET /v1/models`
Returns currently registered model checkpoints in the catalog.

### `POST /v1/images/generations`
Execute text-to-image inference.
- **Request Body**:
  ```json
  {
    "prompt": "String (Required)",
    "negative_prompt": "String (Optional, SDXL only)",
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
- **Response**:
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
- **Request Body**:
  - `lora_id_or_path`: Hugging Face repo ID or local file path
  - `adapter_name`: Unique alias for this adapter
  - `weight_name`: Optional filename (e.g. `lora.safetensors`)
  - `weight`: Scale multiplier (Default: `1.0`)

### `POST /v1/loras/unload`
- **Request Body**:
  - `adapter_name`: Name of adapter to detach

---

## 4. Automated Testing

Run the automated diagnostic suite to verify server health, image generation, and LoRA lifecycle:

```bash
python3 tools/test_inference.py --endpoint "http://127.0.0.1:8000"
```
Output:
```
[TEST] 1. Verifying /health endpoint... [PASS]
[TEST] 2. Verifying /v1/models endpoint... [PASS]
[TEST] 3. Verifying /v1/images/generations endpoint... [PASS] (Artifacts: 1)
[TEST] 4. Verifying dynamic LoRA loading and unloading... [PASS]
ALL TESTS PASSED SUCCESSFULLY.
```
