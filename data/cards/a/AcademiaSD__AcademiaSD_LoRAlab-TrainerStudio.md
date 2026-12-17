# AcademiaSD/AcademiaSD_LoRAlab-TrainerStudio

⭐ 179 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AcademiaSD/AcademiaSD_LoRAlab-TrainerStudio) · 组织维护

**低显存 GPU 上训练多款图像/视频/音乐模型的 LoRA 训练工具**

面向消费级 NVIDIA GPU（描述称 4–8 GB VRAM）的 LoRA 训练器，支持 Qwen-Image、FLUX 系列、Krea 2、Z-Image、SDXL、LTX、Wan、MiniMax-H3、YuE2 等图像/视频/音乐基座模型，采用 NF4 量化模型，提供统一安装与启动器，覆盖 Windows、Linux 与 RunPod。功能包括数据集分析器（重复/模糊/人脸检测）、BiRefNet 掩码损失、输出保留、优化器选择（AdamW/Prodigy 等）、设置建议助手、预览与 ETA 统计，多个训练器有针对 16 GB 显存的显存优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 17+ 个图像/视频/音乐基座模型的 LoRA 训练，含图生编辑 LoRA
- NF4 量化模型配合显存优化，目标 4–8 GB VRAM 显卡
- 数据集分析器检测重复、模糊图像与缺触发词的描述
- 掩码损失（BiRefNet）、输出保留、Prodigy 自动学习率等训练机制

## 适用场景

- 在低显存消费级显卡上为图像模型训练角色或风格 LoRA
- 为 LTX/Wan 视频模型或 YuE 音乐模型训练 LoRA
- 用数据集分析器清理训练集并批量应用修复建议

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  LoRA trainer for
> L54: - **Settings assistant** — 🪄 Suggest settings in the Training Settings of the image trainers proposes steps, learni
> L61: - MAJOR UPDATE **Optimizer selector, with Prodigy** — choose AdamW, AdamW 8-bit, Prodigy or Adafactor above the LR 

## 星数曲线

```mermaid
xychart-beta
    title "AcademiaSD/AcademiaSD_LoRAlab-TrainerStudio 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 149 --> 181
    line [151, 152, 153, 154, 156, 157, 158, 160, 161, 166, 168, 169, 171, 172, 173, 175, 176, 178, 179, 179]
```

2026-11-18 151 → 2026-12-17 179（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e533bd9852c9` · [字段定义](../../DATASET.md)*
