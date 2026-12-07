# shootthesound/Fizgig

⭐ 850 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护 · 中文 README

**面向消费级 GPU 的 LoRA 训练与微调工作室**

Fizgig 是一个用于图像、视频与音乐生成模型的训练工作台：支持对 Klein 9B、Krea 2、MiniMax H3、Qwen Image 2.1、Z-Image Turbo、SDXL、Anima、ACE-Step 等多个基础模型进行 LoRA/LoKR 训练与全模型微调，并配套修复损坏 LoRA、按 epoch 选优、遮罩训练、自动重打标、Studio 渲染预览等工具。支持 Windows/Linux 安装包及源码运行，也提供 RunPod 一键部署用于无 GPU 场景；最低支持 8 GB 显存，覆盖 NVIDIA 与 AMD 显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持图像、视频、音乐模型的 LoRA/LoKR 训练与整模型微调
- 消费级 GPU 可运行，最低 8 GB 显存，含 NVIDIA 与 AMD 路径
- LoRA 修复、epoch 选优、遮罩训练、自动重打标等工作台工具
- 提供 RunPod 一键部署，无需本地安装

## 适用场景

- 在消费级显卡上用自己的照片训练人像 LoRA
- 修复训练效果不佳的 LoRA 而不重新训练
- 在云端租用 GPU 上进行模型微调

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 579 --> 874
    line [603, 690, 714, 721, 730, 743, 748, 764, 771, 774, 776, 779, 785, 788, 799, 802, 809, 813, 814, 822, 826, 830, 836, 845, 847, 850]
```

2026-11-07 603 → 2026-12-07 850（+247）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e03feeadf46b` · [字段定义](../../DATASET.md)*
