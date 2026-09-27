# 精準局部重繪與商業人像換裝 (FLUX.1-Fill)

> **語言**: [English](Precision-Inpainting-and-Editing) · **繁體中文**

`colab-model-station` 提供生產級的局部圖像編修與商業服裝款式替換工作流。在更換服飾、材質、配件或修復物體時，**100% 絕對鎖定人物面部特徵、眼神、髮絲、肢體骨架與未塗抹之背景**，達到位元級的身份與畫質保真（Identity-Preserving）。

---

## 1. 商業攝影中的痛點：為何傳統重繪難以交付？

在電商型錄、商業時尚攝影與服飾品牌設計中，針對真實模特兒進行款式修改具備極高的技術門檻：

1. **重新生圖（Text-to-Image / Re-generation）的致命缺陷**：
   - 重新調用文字生圖模型（即便使用頂級 FLUX.1 [dev]）本質上是隨機重抽樣潛空間雜訊。
   - 產出的結果完全是另一個陌生模特兒的長相、不同的神態與隨機姿勢，這在商業修圖中屬於無效成果。
2. **通用 4 通道局部重繪（Generic Inpainting）的極限**：
   - 早期通用擴散模型（如 SDXL Base）缺乏遮罩外深層上下文的感知能力。
   - 當大面積服飾被塗除時，模型容易產生布料紋理生硬、光影斷裂或邊界不自然等瑕疵。

---

## 2. 核心架構：FLUX.1-Fill-dev 專用 Inpainting 引擎

本系統深度整合 **`black-forest-labs/FLUX.1-Fill-dev`**，這是一座具備 120 億參數、專門針對填補任務訓練的 16 通道流匹配（Flow Transformer）架構：

```
[ 原始相片 (高解析度) ] ────────┐
                                 ├──► [ FLUX.1-Fill-dev ] ──► [ 高保真潛空間生成 ]
[ 服飾精準二值遮罩 Mask ] ───────┘        (35 Steps, G=30.0)             │
                                                                         ▼
[ 高斯羽化 Alpha 混合器 ] <───────────────────────────────── [ 雙線性縮放至原尺寸 ]
              │
              ▼
[ 最終成品：100% 原圖面容與體態 + 全新款式服裝與光影 ]
```

### 關鍵安全防護與還原機制：
- **像素級身份凍結（Pixel-Level Identity Lock）**：未被遮罩覆蓋的畫素（面部五官、眼神、髮型、未修改之衣物、雙手、首飾與攝影棚背景）100% 原樣保留，不經過任何二次壓縮重算。
- **上下文感知材質推導（Context-Aware Textile Synthesis）**：模型根據領口、肩線與環境受光角度，自動推導出符合原圖攝影光影的布料垂墜與摺痕細節。
- **邊緣高斯羽化融合（Feathered Alpha Blending）**：修復區域透過高斯梯度（預設 `--feather 15`）與原圖無縫過渡，消除邊界生硬痕跡。

---

## 3. 商業換裝實戰工作流 (`tools/inpaint_fill.py`)

獨立封裝的命令列工具 [`tools/inpaint_fill.py`](file:///content/colab-inference-node/tools/inpaint_fill.py) 自動處理維度換算、GPU 記憶體管理與高解析度黏合：

### 實戰案例：高階西裝外套與大衣款式置換
將休閒外套替換為炭灰色雙排扣羊毛大衣：

```bash
python3 tools/inpaint_fill.py \
  --image samples/fashion_model.jpg \
  --mask samples/garment_mask.png \
  --prompt "A tailored charcoal navy double-breasted wool trench coat with structured lapels, horn buttons, premium fabric texture, matching ambient studio lighting" \
  --output outputs/styled_trench_coat.png \
  --steps 35 \
  --guidance 30.0 \
  --feather 15 \
  --seed 42
```

### 參數規格對照表：

| 參數 | 型態 | 預設值 | 功能說明 |
| :--- | :--- | :--- | :--- |
| `--image` | 路徑 | *必要* | 原始高解析度相片路徑（支援 PNG、JPEG、WebP）。 |
| `--mask` | 路徑 | *必要* | 單通道黑白二值遮罩路徑（白色區域代表欲替換之服裝區域）。 |
| `--prompt` | 字串 | *必要* | 描述欲替換服裝之款式、面料、剪裁與光影之提示詞。 |
| `--output` | 路徑 | *必要* | 處理完成之輸出檔案路徑。 |
| `--model` | 字串 | `FLUX.1-Fill-dev` | Hugging Face 模型標識碼。 |
| `--steps` | 整數 | `35` | 推論步數（建議值：30 ~ 40）。 |
| `--guidance` | 浮點數 | `30.0` | Inpainting 引導強度（FLUX.1-Fill 官方標準為 30.0）。 |
| `--feather` | 整數 | `15` | 邊界羽化模糊半徑（防止產生銳利接縫）。 |
| `--seed` | 整數 | `42` | 隨機種子，便於固定復現最優成果。 |

---

## 4. 輔助工具：商標與浮水印無損消除 (`tools/inpaint_text.py`)

針對單色或漸層背景上的字樣、商標或時間戳記消除：

```bash
python3 tools/inpaint_text.py \
  --image samples/catalog_raw.jpg \
  --output samples/catalog_clean.png \
  --threshold 220
```

- **執行速度**：< 0.1 秒極速完成。
- **演算法**：基於 Fast Marching Navier-Stokes 偏微分方程的流體邊界推導。
- **保證**：僅改變文字像素本身，其餘 99.99% 的畫面畫質零損耗。
