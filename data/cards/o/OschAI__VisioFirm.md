# OschAI/VisioFirm

⭐ 451 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/OschAI/VisioFirm) · [官网](https://arxiv.org/abs/2509.04180) · 组织维护

**给 CV 数据集标注者的 AI 预标注工具：模型先标，人来修正**

面向计算机视觉数据集的开源标注工具，工作流为模型先做预标注提案、用户在编辑器中审核修正，而非从零绘制。覆盖框、旋转框、多边形、语义分割、分类与视频跟踪等标注类型，单条命令即可在笔记本运行，也可通过 nginx 与 PostgreSQL 部署为多用户服务器。模型栈（Grounding DINO、SAM 2.1、深度估计等）通过 pip extras 可选安装，基础应用约 120 MB，含推理约 1.9 GB。提供 REST API、Python SDK、CLI 与 MCP 接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 预标注：检测模型产出提案，按置信度/类别过滤后一键接受
- SAM 2.1 一键分割返回可编辑多边形，视频支持跟踪传播
- 单张照片生成 3D 边界框，支持 PLY/PCD/LAS 等点云与网格标注
- 导出 COCO/YOLO/VOC/KITTI/nuScenes 等格式并带数据集划分

## 适用场景

- 给目标检测数据集先跑一遍模型再人工修正标注
- 标注视频帧并让跟踪器延续到整段视频
- 在点云上放置并拟合 3D 边界框
- 团队协作标注并按角色管理项目

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L15: **VisioFirm** is an open-source annotation tool for computer vision datasets.
> L109: - **AI pre-annotation**: run a detector over the whole project and get
> L136: - **An assistant and your own agents**: connect any OpenAI-compatible model

## 星数曲线

```mermaid
xychart-beta
    title "OschAI/VisioFirm 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 443 --> 453
    line [444, 445, 447, 449, 448, 449, 450, 451, 452, 451, 451]
```

2026-11-27 444 → 2026-12-26 451（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c04d40b08ca0` · [字段定义](../../DATASET.md)*
