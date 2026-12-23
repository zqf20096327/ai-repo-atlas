# numisveinsson/SeqSeg

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/numisveinsson/SeqSeg) · 个人维护

**给医学影像研究者：从 1-2 个种子点自动分割血管树**

SeqSeg 是一个基于深度学习与几何追踪的血管分割工具：沿血管中心线逐步推进并检测分叉，从 1-2 个种子点生长出完整血管树，局部预测由 nnU-Net 提供。支持 CT 与 MR 三维医学影像，覆盖主动脉、冠状动脉、脑血管、肺血管等解剖结构，提供主动脉 MR/CT 与冠状动脉 CT 的预训练权重，输出可导入 SimVascular 的工程文件。以 Python 包形式通过 pip 安装，提供 CLI 命令 `seqseg run batch`、教程与 Python API，训练模块支持在新数据集上训练 nnU-Net 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅需 1-2 个种子点即可生长完整血管树
- nnU-Net 局部预测结合几何追踪，跨血管尺度工作（约 1mm 冠状动脉至约 30mm 主动脉）
- 提供主动脉 MR/CT 与冠状动脉 CT 预训练权重
- 输出含路径线与轮廓的 SimVascular 工程，并提供 Python API

## 适用场景

- 对 CT/MR 影像中的主动脉、冠状动脉等血管做自动分割与追踪
- 在自己的数据集上训练 nnU-Net 血管分割模型
- 将分割结果导入 SimVascular 做后续血流仿真分析

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L10:  Automatic tracking and segmentation of blood vessels in CT and MR images using deep learning and geometric trackin
> L18: SeqSeg segments vessels **sequentially**, taking steps along vessel centerlines and detecting bifurcations to grow 

## 星数曲线

```mermaid
xychart-beta
    title "numisveinsson/SeqSeg 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-24 26 → 2026-12-23 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e473aed9a715` · [字段定义](../../DATASET.md)*
