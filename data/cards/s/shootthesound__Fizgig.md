# shootthesound/Fizgig

⭐ 953 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**消费级 GPU 上的 LoRA/微调工作台：训练、修复与提取 LoRA/LoKR**

面向图像、视频与音乐生成模型的 LoRA 与微调训练工作台，覆盖多款文本到图像、视频与音频模型。功能包含训练（LoRA、LoKR、全量微调、masked training）、损坏 LoRA 修复、按视觉对比挑选 epoch、Profiler 与 LoRA 提取、AI 自动打标、训练样本预览与 Studio 渲染面板。宣称最低 8 GB 显存即可训练，支持 NVIDIA 与 AMD 显卡，可通过安装器在本地 Windows/Linux 运行，或一键部署到 RunPod 租赁 GPU。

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

- 支持 LoRA、LoKR、全量微调与 masked training 等训练方式
- 无需重训即可修复损坏 LoRA，并提供 LoRA 提取与 Profiler 工具
- 支持 AMD 显卡训练，宣称最低 8 GB 显存起步
- 可部署到 RunPod 租赁 GPU，无需本地安装

## 适用场景

- 在消费级显卡上用自己的图片训练人物/风格 LoRA
- 修复效果不佳的已有 LoRA 而不重新训练
- 训练视频与音乐生成模型的适配器
- 租赁云端 GPU 完成大模型的微调

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 827 --> 943
    line [836, 845, 847, 850, 859, 865, 869, 873, 880, 882, 890, 895, 897, 899, 902, 905, 908, 909, 912, 914, 917, 916, 924, 931, 930, 934, 934]
```

2026-12-04 836 → 2027-01-02 934（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0dfc7c4e1d29` · [字段定义](../../DATASET.md)*
