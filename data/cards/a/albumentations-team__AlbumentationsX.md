# albumentations-team/AlbumentationsX

⭐ 614 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/albumentations-team/AlbumentationsX) · [官网](https://albumentations.ai/pricing) · 组织维护

**面向计算机视觉的 Python 图像增强库**

AlbumentationsX 是一个用于图像增强的 Python 库，从已有数据生成新训练样本以用于深度学习与计算机视觉训练。支持 RGB/灰度/多光谱图像、掩码、边界框（HBB/OBB）、关键点以及 3D 体数据的统一接口，提供 70+ 像素级与空间级变换，并包含医学影像与 3D 专用变换模块。要求 Python 3.11+，从 PyPI 安装，需先自选安装 PyTorch 构建；同时提供商业许可以规避 AGPL 义务，并默认收集使用统计（可关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 处理图像、掩码、边界框、关键点与体数据
- 70+ 像素级与空间级增强，含医学与 3D 变换模块
- 与 PyTorch、TensorFlow 等框架配合使用，属 PyTorch 生态
- 提供社区 MCP 集成，可在 MCP 宿主中检查与校验增强管线

## 适用场景

- 为图像分类和目标检测模型生成增强训练样本
- 对分割掩码、边界框与关键点做同步空间变换
- 医学影像与 3D 体数据的增强
- 通过 MCP 助手检查、验证并导出可复现增强管线

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: **AlbumentationsX** is a Python library for image augmentation. It provides high-performance, robust implementation
> L66: - **Complete Computer Vision Support**: Works with all major CV tasks
> L70: - **Deep Learning Integration**: Works with PyTorch, TensorFlow, and other frameworks. Part of the PyTorch ecosyste

## 星数曲线

```mermaid
xychart-beta
    title "albumentations-team/AlbumentationsX 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25"]
    y-axis "stars" 596 --> 615
    line [597, 601, 604, 605, 607, 606, 608, 609, 610, 612, 611, 612, 613, 614, 614]
```

2026-11-26 597 → 2026-12-25 614（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fbac0ffe9bd1` · [字段定义](../../DATASET.md)*
