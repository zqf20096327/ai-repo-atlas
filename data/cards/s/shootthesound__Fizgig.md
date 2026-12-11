# shootthesound/Fizgig

⭐ 865 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**为消费级 GPU 提供 LoRA 训练、修复与微调的工作台，覆盖图像/视频/音乐模型**

面向消费级 GPU（低至 8 GB 显存）的 LoRA 与基座模型训练工作台：对 Klein 9B、Krea 2、MiniMax H3、Qwen Image 2.1、Anima、Z-Image Turbo、SDXL、ACE-Step 1.5 XL 等模型进行 LoRA/LoKR 训练、全量微调、损坏 LoRA 修复与 epoch 目测挑选。配套 Studio 渲染工作台、数据集标注与图片准备工具，训练照片、视频、声音与语音。无 GPU 可经 RunPod 一键租用部署；提供 Windows/Linux 安装器与视频教程。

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

- 对多个图像、视频、音乐模型训练 LoRA 与 LoKR，支持掩码训练与 CAME/Prodigy 等优化器预设
- 低至 8 GB 显存自动适配，含 int8 加载与 block swap 降显存机制
- 提供 LoRA 修复（无需重训）、LoRA Isolation、风格预设与 Frankenstein 块混合实验
- Studio 渲染工作台可切换 LoRA、队列渲染并按 AdaFace ViT 评分相似度

## 适用场景

- 在自家显卡上用照片集训练人物/风格 LoRA
- 修复训练效果不佳的已有 LoRA 而不重新训练
- 租用 RunPod GPU 免安装跑训练任务
- 为视频与音乐模型微调并预览样本

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 717 --> 878
    line [730, 743, 748, 764, 771, 774, 776, 779, 785, 788, 799, 802, 809, 813, 814, 822, 826, 830, 836, 845, 847, 850, 859, 865, 865]
```

2026-11-12 730 → 2026-12-11 865（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `f250227d151e` · [字段定义](../../DATASET.md)*
