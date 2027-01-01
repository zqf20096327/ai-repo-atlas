# shootthesound/Fizgig

⭐ 934 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**消费级 GPU 上的 LoRA 训练与微调工作台**

面向图像、视频与音乐生成模型的训练/微调/修复/浏览一体化工作台，适配 Klein 9B、Krea 2、MiniMax H3、Qwen Image 2.1、Anima、Z-Image Turbo、SDXL 等多个基础模型，支持 LoRA 与 LoKR 训练、损坏 LoRA 修复、按 epoch 目测选优、遮挡训练与 LoRA 提取。官方标注消费级显卡最低可至 8 GB，也提供 RunPod 租赁 GPU 一键部署路径与 AMD 安装器，另带视频教程。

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

- 支持图像/视频/声音/语音模型的 LoRA 与 LoKR 训练及全量微调
- 官方标注最低 8 GB 显存的消费级 GPU 可训练，含 AMD 安装器
- 提供 RunPod 一键部署路径与 300 GB 卷盘配置说明
- 内置 caption 队列、LoRA Royale、Profiler、Extract 等工作台工具

## 适用场景

- 在自己的消费级 GPU 上为图像/视频模型训练个性化 LoRA
- 修复效果不佳的已有 LoRA 或提取模型中的 LoRA
- 在 RunPod 租赁的 GPU 上无需本地安装即可训练

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 820 --> 944
    line [830, 836, 845, 847, 850, 859, 865, 869, 873, 880, 882, 890, 895, 897, 899, 902, 905, 908, 909, 912, 914, 917, 916, 924, 931, 930, 934]
```

2026-12-03 830 → 2027-01-01 934（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3ab475c9668f` · [字段定义](../../DATASET.md)*
