# Troubleshooting & Diagnostics Guide

> **Language**: **English** · [繁體中文](Troubleshooting-zh)

This runbook documents root-cause analyses, operational diagnostics, and mitigation procedures for common runtime anomalies encountered when serving models and tunnels on `colab-model-station`.

---

## 1. ComfyUI Web GUI Inaccessibility & Infinite Loading Logo

### Symptom:
When accessing the ComfyUI web interface over Tailscale or external tunnels:
- The ComfyUI splash logo spins indefinitely and the node graph never loads.
- The interface briefly appears and immediately disconnects with "Reconnecting..." or a socket error.
- Browser network tab shows pending or failed requests to `/ws?clientId=...` or `/object_info`.

### Root Cause Analysis:
1. **Localhost Binding Constraint**:
   If ComfyUI is launched with `--listen 127.0.0.1`, the socket stack strictly rejects any inbound packet originating from network interfaces (Tailscale virtual IP or Cloudflare tunnel proxy), throwing `ECONNREFUSED`.
2. **Layer 4 vs. Layer 7 Proxy Mismatch**:
   Executing `tailscale serve --bg --tcp 8188 8188` configures a raw Layer 4 TCP forwarder. In Google Colab's userspace networking mode, raw TCP forwarding does not properly negotiate the HTTP/1.1 `Upgrade: websocket` protocol transition required by ComfyUI's client socket (`api.js`).
3. **Google Cloud UDP Rate-Limiting & NAT Jitter**:
   Google Colab's container environment periodically throttles or drops egress UDP traffic. When Tailscale's direct WireGuard peer-to-peer connection is throttled (`netcheck: UDP is blocked, trying HTTPS`), latency spikes to 2–5 seconds and drops persistent WebSocket sessions.

### Resolution:

1. **Verify Server Listening Address & CORS**:
   Ensure ComfyUI runs with `--listen 0.0.0.0`, `--enable-cors-header "*"`, and `--preview-method auto` (already configured in [`engines/comfyui_engine/runner.py`](file:///content/colab-inference-node/engines/comfyui_engine/runner.py)):
   ```bash
   bash engine.sh comfyui restart
   ```
2. **Configure Layer 7 HTTP Reverse Proxy for Tailscale**:
   Always use `--http` mode instead of `--tcp`:
   ```bash
   tailscale serve reset
   tailscale serve --bg --http=8188 8188
   ```
3. **Deploy High-Stability Cloudflare Tunnel**:
   For complex web interfaces with heavy WebSocket traffic, Cloudflare Tunnel provides persistent outbound HTTP/2 and QUIC connections immune to Google Cloud UDP throttling:
   ```bash
   bash engine.sh tunnel cloudflare up 8188
   ```
4. **Use In-Notebook Zero-Latency Proxy**:
   Inside the Google Colab notebook, execute:
   ```python
   from google.colab.output import serve_kernel_port_as_window
   serve_kernel_port_as_window(8188, anchor_text="Open ComfyUI Frontend")
   ```

---

## 2. Tailscale Connection Drops & UDP Packet Jitter

### Symptom:
`tailscale ping <node-ip>` shows latency exceeding 2,000ms, or `tailscaled.log` reports:
```text
netcheck: UDP is blocked, trying HTTPS
NetInfo{varies=false ipv6=false ipv6os=true udp=false ...}
```

### Root Cause:
Google Cloud container firewalls enforce aggressive NAT connection tracking timeouts (typically 30–60 seconds). When no traffic is transmitted, the NAT state table is purged, causing WireGuard UDP packets to be dropped until Tailscale falls back to an encrypted DERP relay server.

### Resolution:
1. **Maintain NAT State via Ping**:
   Send periodic keep-alive pings from the workstation to the Colab node:
   ```bash
   tailscale ping 100.89.217.54
   ```
2. **Check DERP Relay Routing**:
   ```bash
   tailscale netcheck
   tailscale status
   ```
3. **Switch to Cloudflare Tunnel for Web Traffic**:
   If direct UDP peer-to-peer traffic is blocked by corporate firewalls or cloud NAT, route web traffic through Cloudflare Quick Tunnels instead of raw WireGuard.

---

## 3. CUDA Out of Memory (OOM) & Engine Collisions

### Symptom:
```text
torch.cuda.OutOfMemoryError: CUDA out of memory. Tried to allocate X GiB...
```

### Root Cause:
Multiple inference services (e.g. Diffusers FLUX.1 + vLLM or ComfyUI) attempt to occupy the GPU simultaneously. A single FLUX.1 [dev] instance in BF16 allocates ~33 GB VRAM; running alongside an unquantized LLM will exceed capacity even on an A100-80GB.

### Resolution:
1. **Identify Lingering GPU Processes**:
   ```bash
   bash engine.sh status
   fuser -v /dev/nvidia*
   ```
2. **Gracefully Terminate Competing Services**:
   ```bash
   bash engine.sh diffusers stop
   bash engine.sh vllm stop
   bash engine.sh comfyui stop
   ```
3. **Enforce Lower Precision or Offloading on Smaller GPUs**:
   - On NVIDIA L4 (24GB):
     ```bash
     bash engine.sh diffusers start --model "black-forest-labs/FLUX.1-schnell" --precision fp8
     ```
   - On NVIDIA T4 (16GB):
     ```bash
     bash engine.sh diffusers start --model "cyberdelia/CyberRealisticXL" --precision fp16
     ```

---

## 4. Port Conflicts (`Address already in use`)

### Symptom:
```text
OSError: [Errno 98] Address already in use: '0.0.0.0:8000'
```

### Root Cause:
An orphaned Python daemon or crashed process continues holding the network socket.

### Resolution:
1. Locate the PID bound to the conflicting port:
   ```bash
   lsof -i :8000
   # or
   ss -tlpn | grep 8000
   ```
2. Forcibly terminate the process:
   ```bash
   fuser -k 8000/tcp
   ```
3. Restart the desired service via [`engine.sh`](file:///content/colab-inference-node/engine.sh):
   ```bash
   bash engine.sh diffusers start
   ```

---

## 5. Hugging Face Authentication & Gated Model Access

### Symptom:
```text
GatedRepoError: Access to model black-forest-labs/FLUX.1-dev is restricted.
HTTP 401 Unauthorized / HTTP 403 Forbidden
```

### Root Cause:
The model repository is gated (e.g. `black-forest-labs/FLUX.1-dev`) and requires explicit license agreement on Hugging Face, or the `HF_TOKEN` environment variable was not supplied.

### Resolution:
1. Navigate to the Hugging Face model page (e.g. [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)) and click **Agree and access repository**.
2. Supply your User Access Token in Google Colab Secrets as `HF_TOKEN`.
3. In local or container shells, export the token or persist it in `.env`:
   ```bash
   echo "HF_TOKEN=hf_your_actual_token_here" >> .env
   export HF_TOKEN="hf_your_actual_token_here"
   ```

---

## 6. Compute Unit Drain Prevention & Hard Teardown

### Symptom:
Browser tab was closed, but Google Colab runtime continues running in the background, consuming paid compute units.

### Root Cause:
Closing a browser tab does not terminate a Colab virtual machine. Background kernels persist until an idle timeout or maximum session duration is reached.

### Resolution:
1. **Ensure Idle Watchdog is Armed**:
   ```bash
   bash engine.sh watchdog start --timeout 1800
   ```
   The watchdog monitors network traffic on inference ports (8000, 8188, 11434). If no requests are received for 30 minutes, it automatically executes `runtime.unassign()`.
2. **Execute Manual Immediate Teardown**:
   ```bash
   bash engine.sh teardown
   ```
   Or inside a Python cell:
   ```python
   from google.colab import runtime
   runtime.unassign()
   ```
