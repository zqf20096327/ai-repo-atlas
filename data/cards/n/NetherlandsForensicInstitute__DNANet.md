# NetherlandsForensicInstitute/DNANet

⭐ 13 · Python · EUPL-1.2 · 推送 2026-12-30 · [GitHub](https://github.com/NetherlandsForensicInstitute/DNANet) · [官网](https://dnanet.readthedocs.io/en/latest/) · 组织维护

**法医 DNA 图谱深度学习分析工具包：解析 EPG 并调用等位基因**

荷兰法证研究所（NFI）开源的 Python 仓库，用于解析毛细管电泳 .hid 文件并训练、评估深度学习模型；预训练 U-Net 可对 DNA 图谱执行等位基因调用。包含三个组件：机器学习主包（train/evaluate/cross_validate/infer 命令）、基于 R 与 TensorFlow GAN 的两步合成数据生成管线、以及交互式峰值标注工具 dnanet-label。基于 Hydra 配置组合与 PyTorch/Lightning 构建，用 MLflow 跟踪实验。合成管线需独立 R 与 TensorFlow 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预训练 U-Net 直接对 DNA 图谱执行等位基因调用
- 覆盖分割、峰值分类、自编码器重建、Combined PeakNet 四类任务
- simDNAmixtures + GAN 两步法生成合成 EPG 数据
- dnanet-label 交互式标注工具，支持标注者间比较并输出 CSV

## 适用场景

- 对法证 STR 混合样本 EPG 数据训练分割与分类模型
- 用预训练模型对新 DNA 图谱做等位基因调用
- 为峰值标注生成带标签的数据集
- 生成合成电泳信号用于研发数据扩充

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: Deep learning framework for forensic DNA electropherogram (EPG) analysis.
> L11: This a Python repository that can be used to analyze DNA profiles using deep learning. It contains functionality to
> L12: evaluate models. The pre-trained U-Net provided can be used to call alleles in a DNA profile.

## 星数曲线

```mermaid
xychart-beta
    title "NetherlandsForensicInstitute/DNANet 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-01 14 → 2026-12-31 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3ae35d096a24` · [字段定义](../../DATASET.md)*
