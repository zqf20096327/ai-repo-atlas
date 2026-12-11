# pixano/pixano

⭐ 65 · TypeScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/pixano/pixano) · [官网](https://pixano.github.io/) · 组织维护

**为计算机视觉数据集提供 AI 辅助探索与标注的 Python 工具**

CEA List 开源的计算机视觉数据集探索与标注工具：基于 Lance 存储格式实现快速数据集浏览，支持文本、图像、视频（及计划中的 3D 点云）多视图数据，提供 COCO 格式导入导出；内置 CLIP 语义搜索与 SAM 智能分割等 AI 功能辅助标注。以 pip 包与 Docker 镜像分发，启动本地服务器后通过浏览器使用，Python 版本要求 >=3.10、<3.14。README 声明项目处于活跃开发中，API 可能变动。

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

- 基于 Lance 存储格式的快速数据集导航
- 支持文本/图像/视频多视图数据集与 COCO 导入导出
- CLIP 语义搜索与 SAM 智能分割辅助标注
- 提供 pip 包与官方 Docker 镜像两种部署方式

## 适用场景

- 为计算机视觉模型训练整理和浏览图像/视频数据集
- 借助 SAM 智能分割加速图像标注工作
- 在 COCO 等格式与 Pixano 数据集之间转换数据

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
    x-axis ["2026-11-12", "2026-11-30", "2026-12-11"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-12 64 → 2026-12-11 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5375b31120fc` · [字段定义](../../DATASET.md)*
