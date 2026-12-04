# shootthesound/Fizgig

⭐ 836 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/shootthesound/Fizgig) · 个人维护

**消费级 GPU 上的图像/视频/音乐模型 LoRA 训练与修复工作台**

面向消费级 GPU（最低 8 GB 显存）的 LoRA 与微调工作台，支持对 Flux、Krea 2、MiniMax H3、Qwen Image、Z-Image、SDXL、Anima、ACE-Step 等图像、视频与音乐基础模型进行训练、微调、性能分析与 LoRA/LoKR 修复提取。提供标注、训练预览、epoch 对比选择、渲染 Studio、队列管理、显存不足自动恢复等工具，可在本地安装或通过 RunPod 租用 GPU 一键部署运行。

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

- 支持图像、视频与音乐模型的 LoRA/LoKR 训练与微调
- 无需重新训练即可修复损坏的 LoRA
- 提供标注、loss 监控、epoch 预览对比等训练工作台工具
- 支持本地安装与 RunPod 一键云端部署

## 适用场景

- 用自己的照片、视频或声音训练 LoRA 模型
- 在 8–24 GB 显存的显卡上微调主流生图模型
- 修复或提取已有的 LoRA/LoKR 文件
- 通过预览图对比挑选最佳训练 epoch

## 场景标签

`微调` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Fine-tune base models on consumer GPUs — down to 8 GB. Fix broken LoRAs without retraining. Find the best epoch by 
> L4:  A train · fine-tune · repair · explore workbench built end-to-end for Flux 2 Klein 9B , Flux 3 Image Klein , Fibo 2

## 星数曲线

```mermaid
xychart-beta
    title "shootthesound/Fizgig 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 580 --> 859
    line [651, 655, 603, 690, 714, 721, 730, 743, 748, 764, 771, 774, 776, 779, 785, 788, 799, 802, 809, 813, 814, 822, 826, 830, 836]
```

2026-11-01 651 → 2026-12-04 836（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e0d1c7f99ad6` · [字段定义](../../DATASET.md)*
