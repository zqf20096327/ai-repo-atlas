# AcademiaSD/AcademiaSD_LoRAlab-TrainerStudio

⭐ 175 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/AcademiaSD/AcademiaSD_LoRAlab-TrainerStudio) · 组织维护

**低显存 NVIDIA GPU 上的多模型 LoRA 训练工作台**

面向图像、视频与音乐扩散模型的 LoRA 训练工具，支持 Qwen-Image、FLUX 系列、SDXL、LTX、Wan 2.2、YuE2 等多类基础模型。以 GUI 启动器形式提供一站式安装，采用 NF4 模型降低显存占用，可在 4–8 GB VRAM 的 NVIDIA GPU 上运行，支持 Windows、Linux 与 RunPod。内置数据集分析、masked loss、自动选最佳 checkpoint 与 XY 网格评测等功能，需 NVIDIA GPU。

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

- 支持 17 个以上图像/视频/音乐基础模型的 LoRA 训练
- NF4 量化模型使 4–8 GB VRAM GPU 可参与训练
- 数据集分析器检测重复、模糊图片与缺失 caption
- 训练结束自动测试并推荐最佳 checkpoint，输出 XY 网格

## 适用场景

- 在消费级低显存 GPU 上训练人物或风格 LoRA
- 为 ComfyUI 等工作流产出自定义 LoRA 权重
- 用数据集分析器在训练前清理图片与 caption

## 场景标签

`微调` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: AcademiaSD LoRAlab Trainer Studio
> L3:  LoRA trainer for
> L8:  AcademiaSD LoRAlab Trainer Studio

## 星数曲线

```mermaid
xychart-beta
    title "AcademiaSD/AcademiaSD_LoRAlab-TrainerStudio 星数(近 21 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 140 --> 178
    line [143, 145, 147, 150, 151, 152, 153, 154, 156, 157, 158, 160, 161, 166, 168, 169, 171, 172, 173, 175, 175]
```

2026-11-13 143 → 2026-12-12 175（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d148a43e30e9` · [字段定义](../../DATASET.md)*
