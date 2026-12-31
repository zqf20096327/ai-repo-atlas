# ratschlab/DeepSpot

⭐ 110 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ratschlab/DeepSpot) · [官网](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3) · 组织维护

**从H&E病理图像预测空间转录组学表达的深度学习模型**

DeepSpot 提供一个基于 deep-set 神经网络的深度学习模型，将 H&E 病理切片按 spot 切分为图块、以子图块包与邻近 spot 包建模空间上下文，利用预训练病理学基础模型提取特征后预测空间基因表达。支持 Visium spot 级分辨率（DeepSpot）与 Xenium 单细胞级分辨率（DeepCell），提供预训练权重、Visium/Xenium 教程 notebook，并公开 8 TB 的 TCGA 预测数据（3780 样本、4 种癌症类型）。依赖 pathology foundation model 权重（UNI/Hoptimus0/Phikon）需另行下载。面向生物信息学与计算病理学研究者。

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

- 从 H&E 图像预测 spot 级（Visium）与单细胞级（Xenium）空间转录组学
- 提供多个 Visium/Xenium 预训练权重可直接推理
- 公开 8 TB / 5631 万 spot 的 TCGA 预测数据集
- 提供训练与推理教程 notebook 及玩具示例

## 适用场景

- 没有空间转录组测序数据时，从病理切片预测基因表达
- 对 Visium 或 Xenium 数据训练/微调自己的模型
- 下载 TCGA 黑色素瘤、肾癌等预测数据做下游分析

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L42: We introduce DeepSpot, a novel deep-learning model that predicts spatial transcriptomics from H&E images. DeepSpot 
> L47: **Workflow of DeepSpot**: H&E slides are first divided into tiles, each corresponding to a spot. For each spot, we 
> L73: **DeepSpot** for spatial transcriptomics at **spot** resolution:

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpot 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-28", "2026-12-31"]
    y-axis "stars" 107 --> 111
    line [108, 109, 110, 110]
```

2026-12-01 108 → 2026-12-31 110（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4d0bffb82dd2` · [字段定义](../../DATASET.md)*
