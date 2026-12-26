# Dionyz0z/TagAll

⭐ 10 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Dionyz0z/TagAll) · 个人维护

**本地 AI 图片打标与混合搜索的 Windows 桌面应用**

基于 Rust + Tauri v2 与 ONNX Runtime (DirectML) 的本地图片管理应用：为图片自动生成 Danbooru 风格标签、执行 50 语言 OCR、支持标签/语义（英德文）/相似图混合搜索，并提供 Booru 风格批量重命名与一键撤销。全部推理在本地运行，无云依赖与 Python 环境。通过 Releases 提供安装包与便携版，便携版数据与模型全部存于应用目录；需 Windows 10/11 与 DirectX 12 GPU（4GB+ VRAM，可自动回退 CPU），二进制未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 CAFormer B36 打标、SigLIP 2 语义嵌入与 PP-OCR 三条本地推理管线
- DirectML 运行于 NVIDIA/AMD/Intel GPU，无需 CUDA/ROCm，可自动回退 CPU
- 阈值实时重分类：预测结果持久化于 SQLite，调整滑块毫秒级重算无需重跑模型
- 便携版完全独立运行，不向系统写入数据

## 适用场景

- 整理动漫、截图、meme 混杂的本地图片库并自动打标签
- 用自然语言或图片内文字搜索本地图片
- 批量将哈希文件名重命名为 Booru 风格标签名

## 场景标签

`语义搜索` `OCR` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L18: - **Actually understands messy folders:** Auto-tags art, anime, characters, memes, and screenshots — and lets you s
> L43: 1. **Art / Anime / General Tagging — CAFormer B36 (`caformer_b36.dbv4-full`):** 12,476 Danbooru v4 tags in `snake_c
> L44: 2. **Semantic Search & Meme/Photo Tags — SigLIP 2 Base (`384×384`):** Multilingual 768-D embeddings (EN & DE) for m

## 星数曲线

```mermaid
xychart-beta
    title "Dionyz0z/TagAll 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-12-24 9 → 2026-12-26 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f85016f7df2f` · [字段定义](../../DATASET.md)*
