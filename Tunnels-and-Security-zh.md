# 遠端穿透網路、IDE 通道與安全防護

> **語言**: [English](Tunnels-and-Security) · **繁體中文**

`colab-model-station` 提供三種獨立且互補的遠端連線通道，讓開發者能從本地工作站、各類開發者工具（Cursor、OpenCode、VS Code）或 Web 用戶端直接存取無頭 Google Colab GPU 執行環境。

---

## 1. 遠端網路架構圖

```
+-------------------------------------------------------------------------------+
|                             Google Colab GPU VM                               |
|                                                                               |
|  +--------------------+   +--------------------+   +-----------------------+  |
|  |  Tailscale 守護進程|   | Cloudflare 穿透通道|   |  VS Code CLI 遠端通道 |  |
|  | (Userspace 虛擬網) |   |   (cloudflared)    |   |     (code tunnel)     |  |
|  +---------+----------+   +---------+----------+   +-----------+-----------+  |
|            |                        |                          |              |
|            +-------------------+    |    +---------------------+              |
|                                |    |    |                                    |
|                                v    v    v                                    |
|              [ 本地內部推論服務: 8000, 8188, 11434, 22 ]                      |
+-------------------------------------------------------------------------------+
         ^                               ^                         ^
         | WireGuard Mesh 私有網格       | HTTPS 公網反向代理       | 微軟官方中繼伺服器
         v                               v                         v
+-----------------------+   +------------------------+   +----------------------+
| 本地開發工作站        |   | 遠端 Web 存取 /        |   | 本機桌面版 VS Code / |
| (Cursor, OpenCode)    |   | 診斷 Webhook 回調      |   | 瀏覽器 (vscode.dev)  |
+-----------------------+   +------------------------+   +----------------------+
```

---

## 2. 方案 A：Tailscale Mesh 虛擬網格（生產環境首選推薦）

Tailscale 提供基於 WireGuard 協定的點對點加密私有網路，將本地開發機直接連入 Colab 容器內部。

### 2.1 為何必須使用 Userspace Networking 模式？
標準 Docker 與 Google Colab Linux 容器預設不提供 `/dev/net/tun` 設備節點或 Kernel 虛擬網卡權限。`colab-model-station` 採用 `--tun=userspace-networking` 啟動 `tailscaled`，在用戶空間建立全記憶體網路堆疊，並內建 SOCKS5 與 HTTP 輸出代理服務（`localhost:1055`）。

### 2.2 CLI 常用命令

#### 使用 Auth Key 自動認證連線
```bash
# 使用拋棄式或可重複使用的 Auth Key 進行非交談式認證
bash engine.sh tunnel tailscale up --authkey "tskey-auth-xxxxxx"
```

若已於 `.env` 或 Colab `userdata` 中設定 `TAILSCALE_AUTHKEY`，可直接簡化執行：
```bash
bash engine.sh tunnel tailscale up
```

#### 將推論服務連接埠映射至 Tailscale 私網
將特定本地埠暴露給您個人的 Tailscale 私有網格：
```bash
# 暴露 Diffusers / FastAPI 服務（8000 埠）
bash engine.sh tunnel tailscale serve 8000

# 暴露 ComfyUI 服務（8188 埠）
bash engine.sh tunnel tailscale serve 8188

# 暴露 Ollama / vLLM API（11434 / 8000 埠）
bash engine.sh tunnel tailscale serve 11434
```

#### 查詢 Tailscale 運行狀態與 Mesh 專屬 IP
```bash
bash engine.sh tunnel tailscale status
```

#### 斷開 Tailscale 網路連線
```bash
bash engine.sh tunnel tailscale down
```

### 2.3 IDE 整合（Cursor / OpenCode / VS Code Remote）
Tailscale 允許直接透過 SSH 與 Proxy 連入 Colab。參考 [`templates/opencode.json`](file:///content/colab-inference-node/templates/opencode.json) 進行本地客戶端配置：
```json
{
  "remoteHost": "colab-model-station",
  "proxyCommand": "tailscale nc colab-model-station 22"
}
```

---

## 3. 方案 B：Cloudflare 公網穿透通道

Cloudflare Tunnel（`cloudflared`）提供極速、零配置的公網 HTTPS 反向代理。極為適合外部 API 快速測試、Webhook 回呼驗證或向團隊成員展示推論成果。

### 3.1 CLI 常用命令

#### 開啟公網穿透通道
```bash
# 暴露 Diffusers 擴散推論服務（8000 埠）
bash engine.sh tunnel cloudflare up --port 8000

# 暴露 ComfyUI 操作介面（8188 埠）
bash engine.sh tunnel cloudflare up --port 8188
```

終端輸出範例：
```
================================================================
Cloudflare Public Tunnel Established:
  Endpoint: https://random-name-prefix.trycloudflare.com
================================================================
```

#### 關閉公網通道
```bash
bash engine.sh tunnel cloudflare down
```

---

## 4. 方案 C：VS Code Remote Tunnel 遠端通道

使用微軟官方 Remote Tunnels，直接從本機桌面版 VS Code 或任何瀏覽器直接連線並編輯 Google Colab 環境中的程式碼與檔案。

### 4.1 CLI 常用命令

```bash
# 下載並初始化 VS Code CLI 工具
bash engine.sh tunnel vscode setup

# 指定自訂主機名稱並啟動遠端通道
bash engine.sh tunnel vscode start "colab-model-station"
```

透過 GitHub 或微軟帳號授權後：
- 直接在瀏覽器開啟：`https://vscode.dev/tunnel/colab-model-station`
- 在本機 VS Code 連線：選擇 **Remote Tunnels: Connect to Tunnel** 並指定 `colab-model-station`。

---

## 5. 憑證安全與最佳實踐準則

`colab-model-station` 嚴格遵守各項安全防護規範：

1. **嚴禁將敏感 Token 提交至 Git 歷史**：
   - 包含 `HF_TOKEN`、`TAILSCALE_AUTHKEY`、`OPENAI_API_KEY` 等敏感密鑰嚴禁直接寫入代碼或提交。
   - 本地設定檔 `.env` 與憑證目錄 `.tailscale/` 均已被 `.gitignore` 完整忽略。

2. **在 Google Colab 中讀取憑證**：
   建議將密鑰存入 Colab 專屬的 Secrets（左側導航列的鑰匙圖示），於 Notebook 中動態取用：
   ```python
   from google.colab import userdata
   tailscale_key = userdata.get('TAILSCALE_AUTHKEY')
   hf_token = userdata.get('HF_TOKEN')
   ```

3. **在本地工作站中讀取憑證**：
   複製範本檔案 `.env.example` 為 `.env` 並填入個人金鑰：
   ```bash
   cp .env.example .env
   chmod 600 .env
   ```
   所有 CLI 工具與 Python 模組均會透過 `python-dotenv` 自動無縫載入。
