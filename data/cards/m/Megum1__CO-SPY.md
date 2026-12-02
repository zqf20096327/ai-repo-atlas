# Megum1/CO-SPY

⭐ 56 · Python · MIT · 推送 2026-10-25 · [GitHub](https://github.com/Megum1/CO-SPY) · [官网](https://www.cs.purdue.edu/homes/cheng535/) · 组织维护

**AI 生成图像检测模型实现：组合语义与像素特征判别合成图**

CVPR 2025 论文 CO-SPY 的官方实现，将语义特征与像素级伪影特征融合用于检测 AI 生成的图像。仓库提供训练与评估代码、在 CNNDet 与 DRCT-2M 训练集上训练的预训练权重、单张图像推理入口，以及发布在 Hugging Face 的 CO-SPY-Bench 基准（22 个生成模型、5 个真实数据集来源的标注）。面向研究者，需自备数据集与预训练权重，CUDA 环境下以命令行运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供预训练检测权重（progan 与 sd-v1_4 两种训练集）及下载脚本
- 单张图像推理入口，输出合成概率与判定
- 发布 CO-SPY-Bench 基准（22 个生成模型、5 个真实数据集来源）
- 支持端到端训练与分分支训练后校准融合两种流程

## 适用场景

- 检测单张图片是否为 AI 生成
- 在 CO-SPY-Bench 或 AIGCDetectionBenchMark 上复现论文评估结果
- 基于自有数据重新训练或微调检测器

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: - This is the official implementation for CVPR 2025 paper "CO-SPY: Combining Semantic and Pixel Features to Detect 
> L193: ### Inference on a Single Image
> L201: # "CO-SPY Prediction: 0.854 - AI-Generated"

## 星数曲线

```mermaid
xychart-beta
    title "Megum1/CO-SPY 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 52 --> 57
    line [54, 53, 56, 56]
```

2026-10-30 54 → 2026-12-02 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `749eead1de78` · [字段定义](../../DATASET.md)*
