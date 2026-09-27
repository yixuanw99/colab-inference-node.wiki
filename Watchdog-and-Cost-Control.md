# Idle Watchdog & Compute Unit Protection

> **Language**: **English** · [繁體中文](Watchdog-and-Cost-Control-zh)

Google Colab compute instances (especially premium GPUs like the NVIDIA A100 SXM4 80GB) consume paid Compute Units (CU) continuously as long as the virtual machine is allocated.

Closing your browser tab or closing your laptop **does not** stop the Colab runtime; it continues running headlessly until the maximum runtime ceiling is reached (often 12 to 24 hours), which can drain hundreds of compute units in a single night.

`colab-model-station` includes an automated watchdog daemon and programmatic VM unassignment protocol to guarantee zero wasted compute units.

---

## 1. How the Idle Watchdog Works

The watchdog daemon ([`scripts/idle_watchdog.py`](file:///content/colab-inference-node/scripts/idle_watchdog.py)) runs as a detached background service alongside your inference engines.

```
+--------------------------------------------------------------------------------+
| Google Colab GPU Instance                                                      |
|                                                                                |
|  +--------------------+         HTTP GET /v1/metrics          +-------------+  |
|  | Inference Server   | <------------------------------------ |   Idle      |  |
|  | (Diffusers / vLLM) | --------[ {"idle_seconds": 1820} ]--> |  Watchdog   |  |
|  +--------------------+                                       +------+------+  |
|                                                                      |         |
|                                         Idle Threshold Exceeded      |         |
|                                         (idle_seconds >= timeout)    v         |
|                                                          +-------------------+ |
|                                                          | runtime.unassign()| |
|                                                          +-------------------+ |
|                                                                      |         |
|                                                                      v         |
|                                                     [ VM Released & Ceased ]   |
+--------------------------------------------------------------------------------+
```

### Key Safety Mechanisms:
1. **Heartbeat Metric Polling**: Queries the engine's `/v1/metrics` endpoint every 30 seconds to read `idle_seconds`. Every inference request resets this timer to `0.0`.
2. **Inactivity Threshold**: If `idle_seconds >= timeout` (default: 1800s / 30 mins), the watchdog logs an alert and triggers VM teardown.
3. **Engine Failure Circuit Breaker**: If the inference server fails to respond for 10 consecutive checks (5 minutes), the watchdog assumes the service crashed or died and releases the VM rather than burning credits while hung.
4. **Native Colab VM Unassignment**: Invokes Google Colab's native API:
   ```python
   from google.colab import runtime
   runtime.unassign()
   ```
   This immediately shuts down the virtual machine and halts compute unit billing.

---

## 2. CLI Operations

### 2.1 Starting the Watchdog Daemon
```bash
# Start with default 30-minute (1800s) idle threshold
bash engine.sh watchdog start

# Start with a custom 15-minute (900s) idle threshold
bash engine.sh watchdog start --timeout 900
```

### 2.2 Checking Watchdog Status & Logs
```bash
# Check if the watchdog daemon is active
bash engine.sh watchdog status

# Tail the watchdog audit log
bash engine.sh watchdog logs -f
```

Sample audit log output:
```
[2026-09-27 18:15:30] [WATCHDOG] Started monitoring. Port: 8000, Idle Timeout: 1800s, Poll Interval: 30s
[2026-09-27 18:16:00] [WATCHDOG] Heartbeat: Service running | Idle: 30.2s / 1800s
[2026-09-27 18:16:30] [WATCHDOG] Heartbeat: Service running | Idle: 60.3s / 1800s
[2026-09-27 18:25:00] [WATCHDOG] Heartbeat: Service running | Idle: 12.1s / 1800s (Reset by client request)
...
[2026-09-27 18:55:00] [WATCHDOG] ALERT: Triggering runtime teardown due to: Idle time exceeded threshold (1800.5s >= 1800s)
[2026-09-27 18:55:01] [WATCHDOG] Colab runtime unassigned successfully.
```

### 2.3 Stopping the Watchdog Daemon
```bash
bash engine.sh watchdog stop
```

### 2.4 Immediate Manual VM Teardown
To terminate the Colab VM on demand and immediately stop billing:
```bash
bash engine.sh teardown
```

---

## 3. Workstation CLI Automation (`station_ctl.py`)

When managing Google Colab remotely from your local workstation using the Google Colab CLI (`google-colab-cli`), you can check status or execute teardowns remotely:

```bash
# Check remote station status
python3 tools/station_ctl.py status

# Trigger remote teardown from workstation
python3 tools/station_ctl.py stop
```

---

## 4. Cost Optimization Guidelines

To maximize efficiency on paid Google Colab accounts:

1. **Use Appropriate Precision**:
   - For FLUX.1 models, prefer FP8 (`--precision fp8`) or NF4 to operate within 16-24 GB VRAM instead of 32+ GB, allowing execution on less expensive T4/L4/V100 tiers when A100 is unavailable.
   - For LLMs, use AWQ or GGUF 4-bit quantizations (e.g. `Qwen/Qwen2.5-Coder-7B-Instruct-AWQ` or `qwen2.5-coder:7b`).

2. **Always Run the Watchdog**:
   - In both interactive deployment notebooks ([`colab_station.ipynb`](file:///content/colab-inference-node/colab_station.ipynb) and [`colab_station-zh.ipynb`](file:///content/colab-inference-node/colab_station-zh.ipynb)), ensure cell **Step 7: Start Idle Watchdog Daemon** is executed.

3. **Selective Hugging Face Model Prefetching**:
   - Use [`scripts/cache_manager.py`](file:///content/colab-inference-node/scripts/cache_manager.py) to prefetch only necessary models, avoiding storage limits.
