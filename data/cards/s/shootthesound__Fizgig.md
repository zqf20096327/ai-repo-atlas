# shootthesound/Fizgig

⭐ 826 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**消费级 GPU 上的 LoRA 训练与微调工作台，覆盖图像/视频/音频模型**

面向 Flux、Krea、MiniMax H3、Qwen Image、SDXL、ACE-Step 等多个图像、视频与音频基础模型的 LoRA/LoKR 训练工作台：提供打标（含 JoyCaption、WD EVA02 tagger）、训练、显存低至 8 GB 的量化/块交换加载、LoRA 修复与隔离、按样本预览挑选 epoch，以及用于渲染对比的 Studio。支持 NVIDIA 与 AMD 显卡，提供 Windows/Linux 安装器，也可一键部署到 RunPod 租用 GPU。版本迭代频繁，各模型带预设训练配方。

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

- 多模型 LoRA/LoKR 训练：图像、视频、音乐与人声
- 消费级显卡可训，量化 int8 与 block swap 支持低显存卡
- 打标、训练、修复（LoRA Isolation）、预览选 epoch 一体化工作流
- NVIDIA/AMD 双平台支持，可部署到 RunPod

## 适用场景

- 用自己的照片/视频/音频训练人物或风格的 LoRA
- 在 8–16 GB 显存的消费级显卡上做微调
- 修复或隔离已有 LoRA 而不重新训练
- 在 Studio 中对比不同 epoch 的渲染效果

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 25 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 581 --> 848
    line [642, 644, 651, 655, 603, 690, 714, 721, 730, 743, 748, 764, 771, 774, 776, 779, 785, 788, 799, 802, 809, 813, 814, 822, 826]
```

2026-10-30 642 → 2026-12-02 826（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6a0ca987d30e` · [字段定义](../../DATASET.md)*
