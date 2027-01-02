# albumentations-team/AlbumentationsX

⭐ 617 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/albumentations-team/AlbumentationsX) · [官网](https://albumentations.ai/pricing) · 组织维护

**给 CV 研究者生成训练图像增强样本的 Python 库**

Python 图像增强库，从已有样本生成新训练数据，用于深度学习与计算机视觉模型训练。统一 API 处理 RGB/灰度/多光谱图像、掩码、边界框（含 OBB）、关键点及三维体数据，提供 70+ 像素级与空间级变换，另含医学影像与 3D 专用变换，可与 PyTorch、TensorFlow 等框架配合。采用 AGPL-3.0-only 许可，商业闭源使用需购买商业许可。README 还提及通过 MCP 集成在 AI 助手主机中检查与导出管线。默认收集使用统计，可关闭。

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

- 70+ 像素级与空间级增强变换，统一覆盖图像/掩码/框/关键点
- 支持 HBB/OBB 边界框、3D 体数据与医学影像专用变换
- 提供 MCP 集成，可在 Claude Desktop/Cursor 等主机中检查与验证管线
- AGPL-3.0-only 或商业许可双轨授权

## 适用场景

- 为图像分类、检测、分割模型扩充训练样本
- 医学影像数据的体数据增强
- 对带标注框与关键点的数据集做同步增强

## 场景标签

`图像视频处理` `目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L14: **AlbumentationsX** is a Python library for image augmentation. It provides high-performance, robust implementation
> L66: - **Complete Computer Vision Support**: Works with all major CV tasks
> L70: - **Deep Learning Integration**: Works with PyTorch, TensorFlow, and other frameworks. Part of the PyTorch ecosyste

## 星数曲线

```mermaid
xychart-beta
    title "albumentations-team/AlbumentationsX 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 604 --> 618
    line [605, 607, 606, 608, 609, 610, 612, 611, 612, 613, 614, 616, 617, 617]
```

2026-12-03 605 → 2027-01-02 617（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6b2ed0bf2771` · [字段定义](../../DATASET.md)*
