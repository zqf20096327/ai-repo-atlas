# FraunhoferIOSB/goose_dataset

⭐ 26 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/FraunhoferIOSB/goose_dataset) · [官网](https://goose-dataset.de/) · 组织维护

**德国非结构化越野环境的机器人感知数据集及处理工具**

GOOSE（German Outdoor and Offroad Dataset）是面向非结构化越野环境的移动机器人与深度学习数据集：提供相机图像、点云等带标注数据，划分 train/test/validation 三份。仓库本身包含数据处理与可视化代码、不同 baseline 方法的 benchmark 运行工具、2D 数据下载示例脚本及颜色映射等通用配置，同时用于追踪数据集、数据库与网站的问题。数据从项目网页下载；仓库以 MIT 许可，由 Fraunhofer IOSB、慕尼黑联邦国防军大学与科布伦茨大学维护，并附带 ICRA 2026 细粒度语义分割挑战赛信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 越野环境的带标注图像与点云数据集（train/test/validation 三划分）
- 提供数据处理与可视化代码及 baseline benchmark 工具
- 含 2D 数据直接下载与解包的示例脚本
- 附带 ICRA 2026 Field Robotics Workshop 语义分割挑战赛信息

## 适用场景

- 为移动机器人感知研究获取越野环境标注数据
- 运行和对比语义分割 baseline 方法
- 参加 GOOSE 2D 细粒度语义分割挑战赛

## 场景标签

 · 领域:机器人/计算机视觉数据集

## 证据(README 行号)

> L20: The German Outdoor and Offroad Dataset (GOOSE) is a modern dataset specification and accompanying off-road datasets
> L22: This repository contains code to process and visualize data and to run benchmarks on different baseline methods.

## 星数曲线

```mermaid
xychart-beta
    title "FraunhoferIOSB/goose_dataset 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-12-02", "2026-12-08"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-08 24 → 2026-12-08 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-27 · 置信度 high · 依据 README sha `644856ce68ab` · [字段定义](../../DATASET.md)*
