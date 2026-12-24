# shootthesound/Fizgig

⭐ 912 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**消费级 GPU 上的 LoRA 训练微调工作室：训练、修复与提取**

面向图像、视频与音乐生成模型的训练工作台，支持对多款开源模型进行 LoRA/LoKR 训练与全量微调，官方标注最低可在 8 GB 显存的消费级 GPU 上运行。功能覆盖数据集准备、自动打标、训练预览、按 epoch 挑选 LoRA、损坏 LoRA 的无重训修复、性能剖析与 LoRA 提取，并提供 Studio 生成界面。支持本地 Windows/Linux 安装，也可通过 RunPod 租用硬件一键部署而无需本地安装。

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

- 对多款图像/视频/音乐模型提供 LoRA、LoKR 训练与全量微调预设
- 损坏 LoRA 的无重训修复与 LoRA/LoKR 提取工具
- 自动打标（可保存指令并按图修正既有标注）与训练样本预览
- 支持 RunPod 一键部署及 AMD 显卡（MIOpen）训练路径

## 适用场景

- 用自己的照片或素材训练人物/风格 LoRA
- 在低显存消费级 GPU 上微调开源图像模型
- 修复训练失败的 LoRA 并对比各 epoch 效果
- 租用云 GPU 完成大型模型的完整微调

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2
> L8:  Jump to the install instructions

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 791 --> 923
    line [802, 809, 813, 814, 822, 826, 830, 836, 845, 847, 850, 859, 865, 869, 873, 880, 882, 890, 895, 897, 899, 902, 905, 908, 909, 912]
```

2026-11-25 802 → 2026-12-24 912（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `aaccb6584a93` · [字段定义](../../DATASET.md)*
