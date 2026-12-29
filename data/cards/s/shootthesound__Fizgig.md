# shootthesound/Fizgig

⭐ 924 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**消费级 GPU 上的 LoRA 训练与微调工作室，支持图像/视频/音乐模型**

面向消费级 GPU（最低 8 GB）的训练工作台，对 Klein 9B、Krea 2、MiniMax H3、Qwen Image 2.1、Z-Image Turbo、SDXL、Anima、ACE-Step 等模型提供 LoRA/LoKR 训练与全量微调，并覆盖修 LoRA、按 epoch 挑选、Profiler、masked training、打标、量化 int8 加载与 block swap 等配套功能。本地安装外，可通过 RunPod 一键租用 GPU 部署（建议 300 GB 磁盘），并支持 AMD 显卡与 Stream Deck/手机作为控制端。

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

- 支持十余个图像/视频/音乐模型的 LoRA、LoKR 与全量微调
- 消费级 GPU 训练，最低 8 GB 显存，含 int8 转换与 block swap
- LoRA 修复、Profiler、LoRA Royale、masked training 等工作台工具
- 支持 AMD 显卡与 RunPod 一键云部署

## 适用场景

- 在本地消费级显卡上训练自己的图片/视频/声音 LoRA
- 修复已损坏或效果不佳的现有 LoRA
- 无 GPU 时在 RunPod 租用硬件一键部署训练环境

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2
> L13:  No GPU, or want a bigger one? Fizgig runs on rented hardware — one click, nothing to install.

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 812 --> 934
    line [822, 826, 830, 836, 845, 847, 850, 859, 865, 869, 873, 880, 882, 890, 895, 897, 899, 902, 905, 908, 909, 912, 914, 917, 916, 924, 924]
```

2026-11-30 822 → 2026-12-29 924（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3c182529047b` · [字段定义](../../DATASET.md)*
