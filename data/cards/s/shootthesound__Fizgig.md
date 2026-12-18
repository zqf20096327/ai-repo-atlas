# shootthesound/Fizgig

⭐ 897 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**面向消费级 GPU 的 LoRA 训练与微调工作台**

一个为多款图像、视频与音乐生成模型（Klein 9B、Krea 2、MiniMax H3、Qwen Image、SDXL、Anima、ACE-Step 等）构建的训练/微调工作台，覆盖 LoRA 与 LoKR 训练、微调、损坏 LoRA 修复、按 epoch 预览挑选、掩码训练与自动打标等环节。宣称可在最低 8 GB 显存的消费级 GPU 上训练，支持 AMD 显卡相关路径，并可通过 RunPod 在租用硬件上免安装部署，另提供视频教程与发布说明。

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

- 为多款图像/视频/音乐模型提供 LoRA、LoKR 训练与全量微调
- 最低 8 GB 显存消费级 GPU 可训练，含 block swap 等显存适配手段
- 支持损坏 LoRA 修复、LoRA Royale epoch 预览挑选与掩码训练
- 可在 RunPod 上免安装一键部署，提供视频教程

## 适用场景

- 在自己的照片/视频/音频上训练角色或风格 LoRA
- 在消费级 GPU 上对开源生成模型做微调
- 修复表现不佳的已有 LoRA 并挑选最佳 epoch

## 场景标签

`微调` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 764 --> 909
    line [776, 779, 785, 788, 799, 802, 809, 813, 814, 822, 826, 830, 836, 845, 847, 850, 859, 865, 869, 873, 880, 882, 890, 895, 897]
```

2026-11-19 776 → 2026-12-18 897（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ca48b7328a8e` · [字段定义](../../DATASET.md)*
