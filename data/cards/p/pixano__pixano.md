# pixano/pixano

⭐ 65 · TypeScript · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/pixano/pixano) · [官网](https://pixano.github.io/) · 组织维护

**计算机视觉数据集的 AI 辅助探索与标注工具**

CEA List 出品的开源数据集探索与标注工具：基于 Lance 存储格式快速浏览数据集，支持文本、图像、视频多模态（3D 点云在计划中），提供 COCO 格式导入导出。AI 功能包括基于 CLIP 模型的语义搜索和基于 SAM 模型的智能分割辅助标注。以 Python 包（pip）或 Docker 镜像发布，启动本地服务器后通过浏览器使用；Python 版本要求 >=3.10 且 <3.14。README 注明处于活跃开发中，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Lance 存储格式的高速数据集导航
- CLIP 语义搜索与 SAM 智能分割辅助标注
- 支持 COCO 等数据集格式导入导出
- 支持文本、图像、视频多视图数据集

## 适用场景

- 为计算机视觉数据集做探索性浏览与标注
- 利用 SAM 模型加速图像分割标注
- 在 COCO 格式数据集与 Pixano 格式间转换
- 用 CLIP 语义搜索检索数据集样本

## 场景标签

`语义搜索` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L18: Pixano is an open-source tool by CEA List for exploring and annotating your dataset using AI features:
> L23: - **Semantic search** using models like _CLIP_
> L24: - **Smart segmentation** using models like _SAM_

## 星数曲线

```mermaid
xychart-beta
    title "pixano/pixano 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-30", "2026-12-18"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-19 64 → 2026-12-18 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d053a1b75a32` · [字段定义](../../DATASET.md)*
