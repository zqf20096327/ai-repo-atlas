# albumentations-team/AlbumentationsX

⭐ 613 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/albumentations-team/AlbumentationsX) · [官网](https://albumentations.ai/pricing) · 组织维护

**给计算机视觉开发者用的图像数据增强 Python 库**

Python 图像增强库，从已有数据生成新训练样本，覆盖像素级、空间级、医学影像与 3D 体数据变换；统一 API 同时处理图像、掩码、边界框（含 OBB）、关键点与体数据，共 70+ 种增强。需要 Python 3.11+，导入需自装 PyTorch 构建，依赖 OpenCV（任一变体均可）。默认收集使用统计，可关闭。许可为 AGPL-3.0-only 或商业许可。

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

- 70+ 像素级与空间级增强变换，附带医学与 3D 体数据变换
- 统一接口处理 RGB/灰度/多光谱图像、掩码、HBB/OBB 边界框、关键点
- 与 PyTorch、TensorFlow 等框架配合使用
- 通过社区 MCP 集成可在 Claude Desktop/Cursor 等宿主中检视与验证管道

## 适用场景

- 为目标检测/分割/分类训练生成扩充样本
- 医学影像数据增强（HEStain、GibbsRinging 等专用变换）
- 3D 体数据（体积、3D 掩码）的增强流水线搭建

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L14: **AlbumentationsX** is a Python library for image augmentation. It provides high-performance, robust implementation
> L67: - **Simple, Unified API**: One consistent interface for all data types - RGB/grayscale/multispectral images, masks,

## 星数曲线

```mermaid
xychart-beta
    title "albumentations-team/AlbumentationsX 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 595 --> 614
    line [596, 597, 601, 604, 605, 607, 606, 608, 609, 610, 612, 611, 612, 613, 613]
```

2026-11-22 596 → 2026-12-21 613（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2ec49fefcdcc` · [字段定义](../../DATASET.md)*
