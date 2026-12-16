# OschAI/VisioFirm

⭐ 449 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/OschAI/VisioFirm) · [官网](https://arxiv.org/abs/2509.04180) · 个人维护

**给 CV 数据集做 AI 预标注的标注工具，人工复核修正**

开源的计算机视觉数据集标注工具：模型先对项目跑一遍生成预标注提议，用户在编辑器中复核修正而非从零绘制。支持框、旋转框、多边形与分类，覆盖图像与视频；SAM 2.1 一键分割，MoGe-2 从单张照片拟合米制 3D 框；导出 COCO/YOLO/VOC/KITTI/nuScenes 等。单机一条命令即可运行，也可通过 nginx 与 PostgreSQL 部署为多用户服务器；提供 REST API、Python SDK、工作区角色与数据集版本管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型预标注 + 置信度过滤批量接受，人工只做复核修正
- SAM 2.1 一键分割、MoGe-2 单照片生成 3D 包围盒（导出 KITTI/nuScenes）
- 默认模型栈经 transformers/MIT 代码运行，YOLO 系列为 opt-in（AGPL-3.0）
- 支持 OpenAI 兼容模型与 MCP 客户端（Claude Code/Codex）标注，带可撤销 token

## 适用场景

- 给百万级图像项目做快速预标注后人工修正
- 视频标注：标一帧让跟踪器延续到整段视频
- 团队协作标注：工作区角色、PostgreSQL 与作业队列
- 从单张照片标注 3D 包围盒并导出到自动驾驶格式

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: **VisioFirm** is an open-source annotation tool for computer vision datasets.
> L41: - **AI pre-annotation**: run a detector over the whole project and get
> L66: - **An assistant and your own agents**: connect any OpenAI-compatible model

## 星数曲线

```mermaid
xychart-beta
    title "OschAI/VisioFirm 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16"]
    y-axis "stars" 443 --> 450
    line [444, 445, 447, 449, 448, 449]
```

2026-11-17 444 → 2026-12-16 449（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `03d3ed08a74b` · [字段定义](../../DATASET.md)*
