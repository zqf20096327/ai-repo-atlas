# shootthesound/Fizgig

⭐ 909 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**面向消费级 GPU 的 LoRA 训练与微调工作台**

Fizgig 是一个针对多款图像、视频与音乐生成模型的 LoRA/LoKR 训练、微调、修复与预览工作台，支持 Klein 9B、Krea 2、MiniMax H3、Qwen Image 2.1、Ideogram 4.6、Z-Image、SDXL、Anima、ACE-Step 等模型，宣称在低至 8 GB 显存的消费级 GPU 上微调基础模型，并提供损坏 LoRA 修复、按 epoch 目测挑选样本、遮罩训练、AI 自动打标、LoRA Royale 渲染对比、RunPod 云端部署等功能，提供 Windows/Linux 安装包与视频教程。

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

- 支持多款图像/视频/音乐模型的 LoRA、LoKR 与全量微调训练
- 低至 8 GB 显存的消费级 GPU 训练，含 block swap 与 int8 转换
- 损坏 LoRA 修复（LoRA Isolation）与按 epoch 预览挑选
- RunPod 一键云端部署与数据集从 Hugging Face/Drive 直接下载

## 适用场景

- 用自己的照片/视频/声音为图像或视频模型训练 LoRA
- 修复或隔离已有 LoRA 而不重新训练
- 在租用的云端 GPU 上完成从打标到训练的完整流程

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 788 --> 920
    line [799, 802, 809, 813, 814, 822, 826, 830, 836, 845, 847, 850, 859, 865, 869, 873, 880, 882, 890, 895, 897, 899, 902, 905, 908, 909]
```

2026-11-24 799 → 2026-12-23 909（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `de46b3263924` · [字段定义](../../DATASET.md)*
