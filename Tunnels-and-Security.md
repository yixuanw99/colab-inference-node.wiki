# Networking, Remote IDE Tunnels & Security

> **Language**: **English** · [繁體中文](Tunnels-and-Security-zh)

`colab-model-station` provides three independent remote networking channels to connect your local workstation, developer tools (Cursor, OpenCode, VS Code), or web clients directly to headless Google Colab GPU runtimes.

---

## 1. Remote Networking Architecture

```
+-------------------------------------------------------------------------------+
|                             Google Colab GPU VM                               |
|                                                                               |
|  +--------------------+   +--------------------+   +-----------------------+  |
|  |  Tailscale Daemon  |   | Cloudflare Tunnel  |   |  VS Code CLI Tunnel   |  |
|  | (Userspace Network)|   |   (cloudflared)    |   |     (code tunnel)     |  |
|  +---------+----------+   +---------+----------+   +-----------+-----------+  |
|            |                        |                          |              |
|            +-------------------+    |    +---------------------+              |
|                                |    |    |                                    |
|                                v    v    v                                    |
|              [ Local Services: 8000, 8188, 11434, 22 ]                         |
+-------------------------------------------------------------------------------+
         ^                               ^                         ^
         | WireGuard Mesh                | HTTPS Public Proxy       | Microsoft Relay
         v                               v                         v
+-----------------------+   +------------------------+   +----------------------+
| Local Workstation     |   | Remote Web Clients /   |   | Local VS Code /      |
| (Cursor, OpenCode)    |   | Diagnostic Webhooks    |   | Browser (vscode.dev) |
+-----------------------+   +------------------------+   +----------------------+
```

---

## 2. Option A: Tailscale Mesh (Recommended for Production)

Tailscale provides an encrypted, peer-to-peer WireGuard mesh network connecting your local workstation directly to the Colab container.

### 2.1 Why Userspace Networking?
Standard Docker and Google Colab Linux containers do not grant access to `/dev/net/tun` or TUN device kernel privileges. `colab-model-station` runs `tailscaled` with `--tun=userspace-networking`, creating an in-memory network stack with built-in SOCKS5 and outbound HTTP proxies (`localhost:1055`).

### 2.2 CLI Commands

#### Starting Tailscale with an Auth Key
```bash
# Non-interactive activation with ephemeral Auth Key
bash engine.sh tunnel tailscale up --authkey "tskey-auth-xxxxxx"
```

If `TAILSCALE_AUTHKEY` is defined in `.env` or Colab `userdata`, the flag is optional:
```bash
bash engine.sh tunnel tailscale up
```

#### Mapping Inference Endpoints to Tailscale
Expose specific ports to your private Tailscale mesh:
```bash
# Expose Diffusers / FastAPI service (Port 8000)
bash engine.sh tunnel tailscale serve 8000

# Expose ComfyUI Web UI (Port 8188)
bash engine.sh tunnel tailscale serve 8188

# Expose Ollama / vLLM API (Port 11434 / 8000)
bash engine.sh tunnel tailscale serve 11434
```

#### Checking Tailscale Status & IP
```bash
bash engine.sh tunnel tailscale status
```

#### Disconnecting Tailscale
```bash
bash engine.sh tunnel tailscale down
```

### 2.3 IDE Integration (Cursor / OpenCode / VS Code Remote)
Tailscale enables direct SSH and proxy routing into Colab. Configure your client using the template in [`templates/opencode.json`](file:///content/colab-inference-node/templates/opencode.json):
```json
{
  "remoteHost": "colab-model-station",
  "proxyCommand": "tailscale nc colab-model-station 22"
}
```

---

## 3. Option B: Cloudflare Public Tunnel

Cloudflare Tunnels (`cloudflared`) provide instant, zero-configuration HTTPS reverse proxies with public domain names. Ideal for fast external testing, webhook callbacks, or sharing an inference endpoint with remote team members.

### 3.1 CLI Commands

#### Opening a Public Tunnel
```bash
# Expose Diffusers engine (Port 8000)
bash engine.sh tunnel cloudflare up --port 8000

# Expose ComfyUI interface (Port 8188)
bash engine.sh tunnel cloudflare up --port 8188
```

Output:
```
================================================================
Cloudflare Public Tunnel Established:
  Endpoint: https://random-name-prefix.trycloudflare.com
================================================================
```

#### Terminating the Public Tunnel
```bash
bash engine.sh tunnel cloudflare down
```

---

## 4. Option C: VS Code Remote Tunnel

Connect your local desktop VS Code or any web browser directly to the Google Colab environment using Microsoft's official Remote Tunnels.

### 4.1 CLI Commands

```bash
# Download and initialize VS Code CLI
bash engine.sh tunnel vscode setup

# Start the tunnel with a custom machine name
bash engine.sh tunnel vscode start "colab-model-station"
```

Once authenticated via GitHub or Microsoft account:
- Open directly in browser: `https://vscode.dev/tunnel/colab-model-station`
- Open in local desktop VS Code: Select **Remote Tunnels: Connect to Tunnel** and pick `colab-model-station`.

---

## 5. Security & Credential Hygiene

Strict adherence to credential security is enforced across `colab-model-station`:

1. **No Hardcoded Tokens in Git**:
   - Private tokens (`HF_TOKEN`, `TAILSCALE_AUTHKEY`, `OPENAI_API_KEY`) must never be committed to git.
   - `.env` and `.tailscale/` are strictly ignored by `.gitignore`.

2. **Reading Credentials in Google Colab**:
   Store secrets in Colab Secrets (the key icon in the left sidebar) and load them programmatically:
   ```python
   from google.colab import userdata
   tailscale_key = userdata.get('TAILSCALE_AUTHKEY')
   hf_token = userdata.get('HF_TOKEN')
   ```

3. **Reading Credentials on Local Workstations**:
   Copy `.env.example` to `.env` and configure your keys:
   ```bash
   cp .env.example .env
   chmod 600 .env
   ```
   All CLI and Python modules automatically load variables from `.env` via `dotenv`.
