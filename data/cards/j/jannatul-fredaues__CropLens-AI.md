# jannatul-fredaues/CropLens-AI

⭐ 21 · Jupyter Notebook · 推送 2026-12-10 · [GitHub](https://github.com/jannatul-fredaues/CropLens-AI) · [官网](https://croplens-ai.vercel.app) · 个人维护

**三分类花卉图像的 CNN 分类与数据集构建端到端项目**

端到端计算机视觉项目：构建三分类花卉数据集，流程覆盖数据采集与清洗、基于 OpenCV/rembg 的背景去除、旋转/翻转/亮度增强的数据扩充，再用 CNN 或迁移学习架构训练分类模型（CrossEntropyLoss 损失、Adam 优化器），并对图像做 224x224 缩放与噪声过滤。面向科研与实际 AI 应用，目标之一是提供可复现的流程。README 未给出安装与运行命令，也缺少预览图内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenCV / rembg 背景去除预处理
- 旋转、翻转、亮度调整的数据增强
- CNN / 迁移学习训练，CrossEntropyLoss + Adam
- 三分类花卉数据集构建（采集、清洗、增强）

## 适用场景

- 构建可复现的花卉图像分类研究流程
- 对花卉图像做三分类预测
- 学习图像数据清洗与增强的完整流水线

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L2: ## Flower Classification & Dataset Pipeline (3-Class)
> L43: CNN / Transfer Learning;

## 星数曲线

```mermaid
xychart-beta
    title "jannatul-fredaues/CropLens-AI 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-03 20 → 2027-01-02 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-28 · 置信度 high · 依据 README sha `bd291d88d8eb` · [字段定义](../../DATASET.md)*
