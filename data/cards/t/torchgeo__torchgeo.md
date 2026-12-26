# torchgeo/torchgeo

⭐ 4,284 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/torchgeo/torchgeo) · [官网](https://torchgeo.org/) · 组织维护

**面向地理空间数据的 PyTorch 领域库：数据集、采样器、变换与预训练模型**

类似 torchvision 的 PyTorch 领域库，为遥感与地理空间数据提供基准/地理空间数据集、按地理坐标采样小图块的采样器、变换，以及在多光谱影像上预训练的模型权重，采用 torchvision 的多权重 API。支持数据集并集/交集组合、自动 CRS 与分辨率对齐、基于 Lightning 的 datamodule 与任务（分类/回归/语义分割等），并提供 torchgeo 命令行训练接口。面向希望处理地理空间数据的机器学习专家与希望探索机器学习方案的遥感专家。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 地理空间数据集的交集/并集组合与自动 CRS/分辨率对齐
- 按地理坐标采样大图的 RandomPatchSampler 等采样器
- 支持多光谱传感器预训练权重，采用 torchvision 多权重 API
- Lightning datamodule 与 LightningCLI 命令行训练（torchgeo fit/validate/test）

## 适用场景

- 用 Landsat/CDL 组合数据采样训练或预测
- 语义分割、目标检测等遥感任务使用预训练权重做迁移学习
- 用统一接口复现文献中的遥感基准实验

## 场景标签

 · 领域:地球观测/遥感深度学习

## 证据(README 行号)

> L3: TorchGeo is a PyTorch domain library, similar to torchvision, providing datasets, samplers, transforms, and pre-trai
> L5: The goal of this library is to make it simple:
> L7: 1. for machine learning experts to work with geospatial data, and

## 星数曲线

```mermaid
xychart-beta
    title "torchgeo/torchgeo 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4247 --> 4287
    line [4250, 4251, 4252, 4256, 4262, 4261, 4262, 4263, 4266, 4269, 4271, 4272, 4273, 4274, 4276, 4278, 4280, 4279, 4281, 4283, 4284]
```

2026-11-27 4,250 → 2026-12-26 4,284（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `9a88d8e352de` · [字段定义](../../DATASET.md)*
