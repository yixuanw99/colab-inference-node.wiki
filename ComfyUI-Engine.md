# ComfyUI Engine (Headless Workflows)

> **Language**: **English** · [繁體中文](ComfyUI-Engine-zh)

The **ComfyUI Engine** provides a headless, API-driven ComfyUI daemon running on port 8188. It allows workstations and automation pipelines to execute complex, node-based image generation graphs without a graphical browser interface.

---

## 1. Quick Start

### 1.1 Bootstrap ComfyUI
Clone the ComfyUI repository and install all dependencies:

```bash
bash engine.sh setup comfyui
```
This automatically configures:
- `/content/ComfyUI` repository clone
- `requirements.txt` dependencies
- `websocket-client` for streaming graph execution

### 1.2 Service Lifecycle
```bash
# Start ComfyUI daemon (Port 8188)
bash engine.sh comfyui start

# Start with explicit VRAM mode (auto, low, high)
bash engine.sh comfyui start --vram auto

# Check running status and GPU allocation
bash engine.sh comfyui status

# View live execution logs
bash engine.sh comfyui logs -f

# Terminate ComfyUI process and release VRAM
bash engine.sh comfyui stop
```

---

## 2. Programmatic Python Client (`ComfyUIClient`)

The framework includes [`ComfyUIClient`](file:///content/colab-inference-node/engines/comfyui_engine/client.py) for queuing workflow prompts and retrieving generated images over HTTP.

### Example: Dispatching an API Prompt Graph
```python
import json
from pathlib import Path
from engines.comfyui_engine.client import ComfyUIClient

# Initialize client pointing to local or remote ComfyUI instance
client = ComfyUIClient(host="127.0.0.1", port=8188)

# Check service availability
assert client.is_alive(), "ComfyUI daemon is not reachable"

# Load an API workflow graph
workflow_path = Path("engines/comfyui_engine/workflows/sdxl_base_api.json")
prompt_graph = json.loads(workflow_path.read_text())

# Customize prompt node text
# (Node '6' is the positive prompt CLIP text encode in standard SDXL workflow)
if "6" in prompt_graph:
    prompt_graph["6"]["inputs"]["text"] = "A futuristic glass skyscraper in a lush rainforest, 8k photorealistic"

# Submit prompt graph to queue
prompt_id = client.queue_prompt(prompt_graph)
print(f"Submitted workflow prompt ID: {prompt_id}")

# Wait for graph execution to complete and download generated images
image_bytes_list = client.wait_for_completion(prompt_id, timeout=120)

for idx, img_bytes in enumerate(image_bytes_list):
    out_file = Path(f"comfyui_output_{idx}.png")
    out_file.write_bytes(img_bytes)
    print(f"Saved generated image: {out_file.resolve()}")
```

---

## 3. Workflow Templates

Pre-configured, headless-compatible workflow graphs reside in [`engines/comfyui_engine/workflows/`](file:///content/colab-inference-node/engines/comfyui_engine/workflows):

- `sdxl_base_api.json`: Standard SDXL 1.0 base generation graph (CheckpointLoaderSimple -> EmptyLatentImage -> CLIPTextEncode -> KSampler -> VAEDecode -> SaveImage).
- `flux_schnell_api.json`: FLUX.1 [schnell] 4-step generation graph with dual text encoder conditioning.

---

## 4. Automated Testing

Verify ComfyUI service health, compute devices (GPU recognition), node definitions, and queue status using [`tools/test_comfyui.py`](file:///content/colab-inference-node/tools/test_comfyui.py):

```bash
python3 tools/test_comfyui.py --endpoint "http://127.0.0.1:8188"
```
Output:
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

## 5. Web GUI Access & Ingress Options

To interact with the visual node graph directly in a web browser:

1. **Cloudflare Public Tunnel (Recommended for high stability & persistent WebSockets)**:
   ```bash
   bash engine.sh tunnel cloudflare up 8188
   ```
2. **Tailscale Layer 7 HTTP Reverse Proxy**:
   ```bash
   bash engine.sh tunnel tailscale serve 8188
   # Access via: http://colab-model-station:8188
   ```
3. **Google Colab Native In-Notebook Proxy**:
   ```python
   from google.colab.output import serve_kernel_port_as_window
   serve_kernel_port_as_window(8188, anchor_text="Open ComfyUI Frontend")
   ```

For detailed root-cause analysis on WebSocket drops, UDP packet jitter, or infinite loading spinner issues, consult the [Troubleshooting Guide](Troubleshooting).
