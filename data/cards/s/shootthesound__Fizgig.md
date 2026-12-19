# shootthesound/Fizgig

⭐ 899 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**消费级 GPU 上的 LoRA/微调训练工作台，覆盖图像视频音乐模型**

面向消费级 GPU（低至 8 GB 显存）的 LoRA 与全量微调训练工具，支持 Klein 9B、Krea 2、MiniMax H3、Qwen Image 2.1、Ideogram 4.6、Z-Image、SDXL、Anima、ACE-Step 等图像、视频与音乐模型。功能覆盖训练、微调、LoRA/LoKR 修复与提取、自动配文、掩码训练、epoch 样图对比（LoRA Royale）、块交换与 int8 转换以适配低显存；可通过本地安装或 RunPod 一键部署租用 GPU 运行，提供 Windows/Linux 安装器与视频教程。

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

- 支持图像、视频、音乐多模态模型的 LoRA、LoKR 与全量微调
- 消费级 GPU 训练，低至 8 GB 显存，支持块交换与 int8 加载
- LoRA 修复/隔离、自动重配文、epoch 样图渲染与 Likeness 评分（AdaFace ViT）
- 提供 RunPod 一键部署，无需本地安装即可租用 GPU 训练

## 适用场景

- 在本地消费级显卡上用自己的照片/视频/音频训练 LoRA
- 修复或隔离效果不佳的现成 LoRA 而不重新训练
- 对比不同 epoch 的样图挑选最佳训练节点
- 在 RunPod 租用 B300/RTX 5090 等显卡做全量微调

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 767 --> 911
    line [779, 785, 788, 799, 802, 809, 813, 814, 822, 826, 830, 836, 845, 847, 850, 859, 865, 869, 873, 880, 882, 890, 895, 897, 899]
```

2026-11-20 779 → 2026-12-19 899（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5544c3e69460` · [字段定义](../../DATASET.md)*
