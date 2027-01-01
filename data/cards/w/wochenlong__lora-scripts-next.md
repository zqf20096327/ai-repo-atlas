# wochenlong/lora-scripts-next

⭐ 310 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/wochenlong/lora-scripts-next) · [官网](https://wochenlong.github.io/lora-scripts-next/) · 组织维护 · 中文 README

**Windows 中文 LoRA 训练 GUI：本地显卡训练角色/画风 LoRA**

面向 Windows 的开源 LoRA 训练图形界面，提供中英文文档。用户用本地 NVIDIA GPU 训练二次元角色、人像或插画画风 LoRA，工作流覆盖数据集整理、WD14 自动打标与标签编辑、训练监控与样图对比。以桌面安装包、便携包和源码三种形式分发，Kohya 等训练引擎从设置页按需安装；模型与引擎有兼容矩阵，部分组合无集成入口。打标与字幕功能支持远程视觉 API 与本地 Qwen 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个界面集成多个训练引擎（Kohya/Anima Fast/Musubi/AI Toolkit/DiffSynth-Studio/KohakuMossTrainer）
- WD14 自动打标与标签编辑，附中文标签词典
- 训练监控与固定 prompt/seed 的样图对比
- 支持 MOSS-Image、Qwen-Image-2.1、SDXL、Flux 等多模型的兼容矩阵

## 适用场景

- 用自己显卡训练二次元角色 LoRA
- 训练插画风格的 LoRA 并在不同场景验证
- 整理图片数据集并自动生成标签

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Next Trainer is an open-source LoRA training GUI for Windows with Chinese and English documentation. Use a local NVI
> L83: **Kohya · Anima Fast · Musubi · AI Toolkit · DiffSynth-Studio · KohakuMossTrainer**
> L103: |Model|Kohya|Anima Fast|Musubi|AI Toolkit|DiffSynth-Studio|KohakuMossTrainer|

## 星数曲线

```mermaid
xychart-beta
    title "wochenlong/lora-scripts-next 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 288 --> 312
    line [290, 292, 293, 294, 295, 296, 295, 297, 298, 301, 303, 304, 305, 309, 310]
```

2026-12-02 290 → 2027-01-01 310（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `586bdc1de816` · [字段定义](../../DATASET.md)*
