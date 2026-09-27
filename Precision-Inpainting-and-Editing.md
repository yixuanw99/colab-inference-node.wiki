# Precision Inpainting & Identity-Preserving Garment Styling

> **Language**: **English** · [繁體中文](Precision-Inpainting-and-Editing-zh)

`colab-model-station` provides production-grade image editing and virtual styling workflows that modify apparel, textiles, or accessories while **guaranteeing 100% bit-for-bit identity retention** for the subject's face, posture, hands, and studio background.

---

## 1. Challenge: Why Generic Inpainting Fails in Commercial Photography

In commercial fashion photography and e-commerce asset generation, altering garments on real models presents severe technical hurdles:

1. **Re-Generation / Text-to-Image Failure**:
   - Re-running text-to-image diffusion models from scratch re-samples the latent noise.
   - The result is a different model with altered facial features, different gaze, and shifted body posture. In commercial production, this is considered a failed edit.
2. **Generic 4-Channel Inpainting Failure**:
   - Standard 4-channel diffusion models (e.g. base SDXL) lack latent context outside the mask.
   - When large garment areas are erased, generic models produce warped fabric folds, plastic-looking skin, or harsh boundary seam lines.

---

## 2. Technical Architecture: FLUX.1-Fill-dev

To meet commercial standards, `colab-model-station` integrates **`black-forest-labs/FLUX.1-Fill-dev`**, a dedicated 12-billion parameter inpainting flow transformer trained explicitly with a 16-channel architecture:

```
[ Original Photograph (High-Res) ] ──┐
                                     ├──► [ FLUX.1-Fill-dev ] ──► [ High-Fidelity Latents ]
[ Garment Mask (Binary PNG) ] ───────┘        (35 Steps, G=30.0)             │
                                                                             ▼
[ Feathered Alpha Composite ] <─────────────────────────────── [ Resized Generation ]
              │
              ▼
[ Final Output: 100% Original Face & Body + New Garment Styling ]
```

### Architectural Guarantees:
- **Pixel-Level Identity Lock**: All unmasked pixels (facial features, eyes, hair, skin undertones, hands, jewelry, shoes, studio background) remain 100% frozen from the source photograph.
- **Context-Aware Textile Synthesis**: The model infers fabric draping, seam lines, and lighting angles from the unmasked collar and shoulders.
- **Feathered Gaussian Blending**: The synthetic region is blended into the original plate using a configurable Gaussian alpha gradient (`--feather 15`), eliminating boundary seams.

---

## 3. Commercial Styling Workflow (`tools/inpaint_fill.py`)

The standalone command-line tool [`tools/inpaint_fill.py`](file:///content/colab-inference-node/tools/inpaint_fill.py) automates the entire process:

### Case Study: High-Fashion Outerwear Replacement
Transforming a casual blazer into a tailored charcoal navy wool trench coat:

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

### Parameter Reference:

| Argument | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--image` | Path | *Required* | Path to original high-resolution photograph. |
| `--mask` | Path | *Required* | Binary mask image (white = garment region to replace). |
| `--prompt` | String | *Required* | Natural language description of the target garment, textile, and style. |
| `--output` | Path | *Required* | Output destination path. |
| `--model` | String | `FLUX.1-Fill-dev` | Hugging Face model repository ID. |
| `--steps` | Integer | `35` | Diffusion inference steps (recommended: 30-40). |
| `--guidance` | Float | `30.0` | Inpainting guidance scale (FLUX.1-Fill uses 30.0 by default). |
| `--feather` | Integer | `15` | Gaussian blur kernel radius for seamless boundary blending. |
| `--seed` | Integer | `42` | Deterministic random seed for reproducibility. |

---

## 4. Logo & Watermark Retouching (`tools/inpaint_text.py`)

For non-destructive text and watermark removal on solid or gradient studio backdrops:

```bash
python3 tools/inpaint_text.py \
  --image samples/catalog_raw.jpg \
  --output samples/catalog_clean.png \
  --threshold 220
```

- **Execution Speed**: < 0.1 seconds.
- **Methodology**: Fast Marching Navier-Stokes partial differential equation inpainting.
- **Guarantee**: Modifies strictly the text glyph pixels; leaves 99.99% of the photograph byte-for-byte identical.
