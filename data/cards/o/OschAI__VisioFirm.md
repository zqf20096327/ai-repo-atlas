# OschAI/VisioFirm

⭐ 448 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/OschAI/VisioFirm) · [官网](https://arxiv.org/abs/2509.04180) · 组织维护

**计算机视觉数据集的 AI 辅助标注工具**

开源的计算机视觉数据集标注工具：模型先跑一遍生成预标注建议，人工只需审核与修正，而非从零绘制。支持边界框、旋转框、多边形、分类，覆盖图像与视频，SAM 2.1 一键分割，MoGe-2 从单张照片估深度生成 3D 边界框。单机一条命令即可运行，也可作为多用户服务端部署（nginx、PostgreSQL、Redis 任务队列），提供 REST API、OpenAPI schema 与 Python SDK，导出 COCO/YOLO/VOC/KITTI/nuScenes 等格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 预标注：检测模型全项目跑一遍，置信度滑块过滤，Blind Trust 一键接受
- SAM 2.1 一键分割与 SAM 2 视频传播、OpenCV 跟踪器补帧
- MoGe-2 单照片深度估计，3D 边界框导出 KITTI/nuScenes
- 团队工作区（owner/editor/viewer 角色）与 REST API、Python SDK

## 适用场景

- 给目标检测/分割项目快速生成预标注再人工修正
- 标注视频帧并用跟踪器把框带到整段视频
- 团队协作管理标注项目并按训练所需格式导出数据集

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: **VisioFirm** is an open-source annotation tool for computer vision datasets.
> L40: - **AI pre-annotation**: run a detector over the whole project and get
> L43: - **One-click segmentation**: click an object and SAM 2.1 returns its outline as

## 星数曲线

```mermaid
xychart-beta
    title "OschAI/VisioFirm 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-14"]
    y-axis "stars" 443 --> 450
    line [444, 445, 447, 449, 448, 448]
```

2026-11-15 444 → 2026-12-14 448（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d7c5d4ad0315` · [字段定义](../../DATASET.md)*
