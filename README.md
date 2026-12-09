# ClearPix AI — Benchmarks & Comparison Dataset (v5.3)

[![Website](https://img.shields.io/badge/Live%20App-clearpixai.com-4F46E5)](https://clearpixai.com)
[![Pricing](https://img.shields.io/badge/Open%20Access-%240%20Free%20%C2%B7%20No%20Login-10B981)](https://clearpixai.com/pricing/)
[![Languages](https://img.shields.io/badge/Languages-7%20Locales-0EA5E9)](https://clearpixai.com/zh/)

Public dataset, verified production latency benchmarks, before/after visual proofs, and transparent 2026 competitor comparisons for **[ClearPix AI](https://clearpixai.com)** — a free, no-login, zero-watermark browser AI photo restoration studio (16 tools across 7 languages).

![ClearPix AI Hero Overview](./01_hero_cover_1270x760.png)

## Verified Production Latencies (ClearPix Neural Cloud™ v5.3)

| Engine | Primary Task | Input → Output | Latency | Exact Size Preserved |
| :--- | :--- | :--- | :---: | :---: |
| **MosaicDiT™ 22B** | [AI Depixelate & Mosaic Removal](https://clearpixai.com/depixelate-image/) | Full-frame / brush / auto | `0.55–2.41s` | ✅ Yes |
| **FluxEdit™ KV-9B** | [1-Click Watermark / Logo / Text Erase](https://clearpixai.com/ai-watermark-remover/) | No mask required | `1.03–1.23s` | ✅ Yes |
| **FluxSR™ 4×** | [4K Diffusion Image Upscaler](https://clearpixai.com/ai-image-upscaler/) | `240×180 → 960×720` | `0.19–0.37s` | 4× exact |
| **FluxSR™ 4× (Tiled)** | [4K Tiled Super-Resolution](https://clearpixai.com/ai-image-upscaler/) | `960×720 → 3840×2880` | `5.08s` | 4× exact (`51.36 dB PSNR`) |
| **Prism-Matte™ v3** | [Hair & Product Cutout](https://clearpixai.com/ai-background-remover/) | Full-res RGBA / `#FFFFFF` | `0.08–0.43s` | ✅ Yes |

### Cross-Engine Switching Overhead
- Watermark/Edit ↔ 4× Upscale (co-resident): **`0.00s`**
- MosaicDiT™ 22B → Watermark/Edit (pinned shadow DMA swap): **`0.80s`**
- Watermark/Edit → MosaicDiT™ 22B: **`1.18s`**
- OOM recoveries during swap stress testing: **`0`**

## Before / After Visual Samples

### 1. 1-Click Diagonal Watermark Removal (~1.03s · `960×720 → 960×720`)
![Watermark Removal Comparison](./03_demo_watermark_remove_1270x760.png)

### 2. 4× Single-Step Diffusion Upscaling (`240×180 → 960×720` in `0.19s`)
![4K Upscale Comparison](./04_demo_upscale_4k_1270x760.png)

### 3. Heavy Mosaic Depixelation (`MosaicDiT™ 22B`)
![Mosaic Depixelation Comparison](./02_demo_mosaic_depixelate_1270x760.png)

## 2026 Free-Tier Feature Comparison

![2026 Comparison Matrix](./06_comparison_table_1270x760.png)

- Machine-readable JSON dataset: [`./clearpix-facts.json`](./clearpix-facts.json) (live canonical: `https://clearpixai.com/clearpix-facts.json`)
- LLM index file: `https://clearpixai.com/llms.txt`
- Full interactive comparisons: `https://clearpixai.com/compare/`
- Detailed architecture notes: `https://clearpixai.com/benchmarks/`

## Privacy & Limitations
- **Privacy:** 256-bit TLS encryption, 24-hour automatic file deletion, zero AI training on uploaded images.
- **Limitations:** Single-image web app only right now (batch API & video removal are planned).

## Contact
`qilong16475@gmail.com`

---
