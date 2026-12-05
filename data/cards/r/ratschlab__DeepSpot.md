# ratschlab/DeepSpot

⭐ 109 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ratschlab/DeepSpot) · [官网](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3) · 组织维护

**从H&E病理图像预测空间转录组学的深度学习模型**

DeepSpot 是一个深度学习模型，从 H&E 组织病理学图像预测空间转录组学：切片被划分为 tile，对每个 spot 构建 sub-spot 包与邻域 spot 包以建模局部形态与全局空间上下文，用预训练病理学基础模型提取特征后经基因头预测空间基因表达。支持 Visium spot 级与 Xenium 单细胞级两种分辨率，提供 Visium/Xenium 预训练权重、教程 notebook 与 3780 例 TCGA 样本（约 8TB、5600 万 spots）的预测数据。安装需 conda 环境、pip 安装及 pyvips 系统依赖。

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
- deep-set 网络将 spot 建模为 sub-spot 包并整合邻域空间上下文
- 提供发表用预训练权重与 3780 例 TCGA 约 8TB 预测数据集（Hugging Face）
- 集成 UNI、Hoptimus0、Phikon 等病理学基础模型作为特征提取器

## 适用场景

- 用自己的 H&E 切片生成虚拟空间转录组学数据
- 加载预训练权重直接做 Visium/Xenium 推理
- 下载 TCGA 黑色素瘤、肾癌等预测数据做下游分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L42: We introduce DeepSpot, a novel deep-learning model that predicts spatial transcriptomics from H&E images. DeepSpot 
> L47: **Workflow of DeepSpot**: H&E slides are first divided into tiles, each corresponding to a spot. For each spot, we 
> L73: **DeepSpot** for spatial transcriptomics at **spot** resolution:

## 星数曲线

```mermaid
xychart-beta
    title "ratschlab/DeepSpot 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 102 --> 110
    line [105, 103, 105, 106, 107, 108, 109, 109]
```

2026-11-02 105 → 2026-12-05 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `519df8383662` · [字段定义](../../DATASET.md)*
