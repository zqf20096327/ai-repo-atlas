# ArchAngelAries/TagScribeR

⭐ 38 · Python · GPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/ArchAngelAries/TagScribeR) · 个人维护

**本地 GPU 数据集标注工作室：图像打标、清洗与 LoRA 训练一体**

面向 AI 图像训练的数据集工作室：批量浏览与过滤数千张图片，用本地视觉语言模型（Transformers）或 booru tagger 生成自然语言描述与标签，经词级 diff 审核后写入；附带数据集健康检查（重复/模糊/低分辨率）、元数据隐私清理、图像编辑器与 kohya 风格导出，并在应用内原生训练 LoRA（11 个模型家族，按空闲显存自动选 fp8/INT8/4-bit 底模）。本地运行于 AMD ROCm / NVIDIA CUDA / CPU，数据不出本机，API 密钥存于系统钥匙串。安装需 Python 3.12 与 Git，安装脚本自动检测 GPU 选择 PyTorch 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地视觉模型（Qwen3-VL、JoyCaption 等）与 WD v3 tagger 打标，词级 diff 审核后应用
- 数据集健康检查：重复、模糊、低分辨率检测与宽高比分桶预览
- 应用内原生 LoRA 训练，含暂停续训、样本预览与显存/RAM 监控条
- 元数据隐私审计与无损清理，API 密钥存于 OS 钥匙串

## 适用场景

- 为图像 LoRA 训练批量生成并人工审核标注
- 清理训练集：去重、删模糊图、抹除 GPS/设备等元数据
- 在 AMD ROCm 显卡上本地跑视觉模型与训练

## 场景标签

`图像视频处理` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5: **TagScribeR** is a local, GPU-accelerated studio for building AI training datasets and training LoRAs on them. Brow
> L41: - **Current vision models** through Transformers 5 (Qwen3-VL, Qwen3.5, Gemma 4, JoyCaption and others), any
> L62: - **Native LoRA training** inside the app: built-in presets, an adaptive learning rate, per-image hard-image

## 星数曲线

```mermaid
xychart-beta
    title "ArchAngelAries/TagScribeR 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-07 38 → 2026-12-07 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6bb4071c0dbf` · [字段定义](../../DATASET.md)*
