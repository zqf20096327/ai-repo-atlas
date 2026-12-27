# pixano/pixano

⭐ 65 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/pixano/pixano) · [官网](https://pixano.github.io/) · 组织维护

**计算机视觉数据集的 AI 辅助探索与标注工具**

Pixano 是 CEA List 开发的数据为中心的计算机视觉数据集探索与标注工具，以 Python 包和本地服务形式提供：基于 Lance 存储格式快速导航数据集，支持文本/图像/视频多模态数据集（3D 点云在计划中），提供 COCO 格式导入导出。AI 功能方面支持 CLIP 语义搜索与 SAM 智能分割辅助标注。安装需 Python 3.10–3.13，通过 pixano init 初始化数据目录后启动本地服务，网页界面访问 7492 端口。项目处于活跃开发中，API 可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Lance 存储格式的数据集快速导航
- CLIP 模型语义搜索与 SAM 模型智能分割
- 支持 COCO 等数据集格式的导入导出
- 提供文本/图像/视频多模态数据集支持

## 适用场景

- 为计算机视觉项目标注图像/视频数据集
- 用语义搜索浏览大规模标注数据
- 在不同标注格式之间转换数据集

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
    x-axis ["2026-11-28", "2026-11-30", "2026-12-27"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-28 64 → 2026-12-27 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `37c583429527` · [字段定义](../../DATASET.md)*
