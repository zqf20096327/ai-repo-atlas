# PointCloudYC/ResPointNet2

⭐ 51 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/PointCloudYC/ResPointNet2) · 组织维护 · 中文 README

**工业点云语义分割模型 ResPointNet++ 及配套数据集**

论文配套仓库：将深度残差学习与 PointNet++ 结合，构建带 U-Net 风格编码器-解码器结构的点云语义分割网络，面向工业管道与结构构件（管道、泵、罐、工字梁、矩形梁）的自动识别，服务于竣工 BIM 建模。附带专家标注的 PSNet5 数据集（8000 万点、4 个工业场景、约 4000 平方米），提供数据下载与预处理脚本、分布式训练与评估命令、conda/uv 安装脚本及自定义 CUDA 算子编译步骤。许可为 MITNC-1.1（非 OSI 开源）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ResPointNet++ 网络：局部聚合算子 + 残差瓶颈模块 + U-Net 式编码器-解码器结构
- PSNet5 数据集：4 个工业场景、约 8000 万标注点、5 类语义
- 提供 conda 与 uv 两种安装脚本，支持分布式训练
- 提供训练与评估脚本及预训练模型下载入口

## 适用场景

- 对工业场景 LiDAR 点云做管道与结构构件的语义分割
- 基于点云自动生成竣工 BIM 模型中的构件识别
- 作为点云分割研究的基准数据集与基线对比

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: Currently, as-built building information modeling (BIM) models from point clouds show great potential in managing b
> L87: PSNet5 dataset contains 80 million data points collected from four different industrial scenes covering nearly 4000
> L19: - Python 3.10

## 星数曲线

```mermaid
xychart-beta
    title "PointCloudYC/ResPointNet2 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-12-26 51 → 2026-12-27 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `55694a9ab08c` · [字段定义](../../DATASET.md)*
