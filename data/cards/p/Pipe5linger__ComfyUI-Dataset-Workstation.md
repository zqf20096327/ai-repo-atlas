# Pipe5linger/ComfyUI-Dataset-Workstation

⭐ 21 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) · [官网](https://registry.comfy.org/nodes/comfyui-dataset-workstation) · 个人维护

**为角色 LoRA 训练生成与筛选数据集的 ComfyUI 节点套件**

ComfyUI 自定义节点套件，包含 8 个核心节点：2,275 个姿势的 5 层矩阵序列器、双通道提示词/训练标注编译器、以及基于 Laplacian 方差与 InsightFace buffalo_l（CPUExecutionProvider）的生物特征筛选门，用于剔除不合格图像。附带 FastAPI 数据集策展工作室（端口 8886），提供 65 槽位配额矩阵、快捷键分级、参考图对比检查、Ollama 视觉质检与 JoyCaption 批量标注，后台使用 SQLite WAL。默认 SFW，可选成人内容包需环境变量启用。安装方式为浅克隆至 ComfyUI custom_nodes 或外部工作区同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,275 姿势 × 270 服装的 5 层数据集矩阵序列器
- InsightFace buffalo_l 相似度与清晰度双重筛选门
- FastAPI 策展工作室：K/L/X 快速分级与 6 面板参考对比
- 10 个内置工作流覆盖 Flux、SDXL、Illustrious、Pony、Z-Image-Turbo

## 适用场景

- 为角色 LoRA 训练批量生成结构化数据集
- 按生物特征相似度自动剔除低质量训练图像
- 通过网页工作室对生成图像做快速人工分级

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: A cross-platform, SFW-by-default ComfyUI custom-node suite, deterministic 5-tier pose/wardrobe matrix (`2,275` autho
> L42:  - `👑 2. 65-Pose Matrix Sequencer (T1-T5)` (`ZITMatrixSequencerNode`) — Cycles 5 tiers / 65 slots × 35 rounds (`2,2
> L54: 3. **Dataset Balance & Curation Studio** (`python run_studio.py` / `tools/curation/dataset_450_webui.py`, `http://1

## 星数曲线

```mermaid
xychart-beta
    title "Pipe5linger/ComfyUI-Dataset-Workstation 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21]
```

2026-12-18 19 → 2026-12-21 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1c025eb25e97` · [字段定义](../../DATASET.md)*
