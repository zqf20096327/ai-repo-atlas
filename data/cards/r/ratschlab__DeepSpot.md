# ratschlab/DeepSpot

⭐ 108 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/ratschlab/DeepSpot) · [官网](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3) · 组织维护

**从 H&E 病理图像预测空间转录组学的研究模型库**

DeepSpot 是一个深度学习模型，从 H&E 病理图像预测空间基因表达：先将切片切分为 tile（对应 spot），以 sub-spot 包与邻近 spot 包建模空间上下文，用预训练病理学基础模型提取特征后预测基因表达。支持 Visium spot 级与 Xenium 单细胞级分辨率，提供 Visium/Xenium 预训练权重、训练/推理教程 notebook，并公开 3,780 例 TCGA 样本约 8TB 的预测数据。以 Python 包发布，依赖 conda 环境与 pyvips，用户需自行下载病理基础模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 H&E 图像预测空间转录组学，支持 Visium spot 级与 Xenium 单细胞级分辨率
- 利用病理学基础模型（UNI、H-optimus-0、Phikon）提取 tile 特征
- 提供预训练权重与带 toy example 的 notebook 教程
- 公开 3,780 例 TCGA 样本、约 5,600 万 spot 的预测数据集

## 适用场景

- 为自己的 H&E 切片生成虚拟空间转录组学数据
- 用预训练权重对 Visium/Xenium 数据做推理
- 下载数据用于数字病理与计算病理研究

## 场景标签

 · 领域:生物医学/计算病理学

## 证据(README 行号)

> L42: We introduce DeepSpot, a novel deep-learning model that predicts spatial transcriptomics from H&E images. DeepSpot 
> L47: **Workflow of DeepSpot**: H&E slides are first divided into tiles, each corresponding to a spot. For each spot, we 

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpot 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-23", "2026-11-26", "2026-11-28"]
    y-axis "stars" 102 --> 109
    line [103, 104, 105, 103, 105, 106, 107, 108, 108]
```

2026-10-26 103 → 2026-11-28 108（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ccd4f39f3e59` · [字段定义](../../DATASET.md)*
