# FraunhoferIOSB/goose_dataset

⭐ 27 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/FraunhoferIOSB/goose_dataset) · [官网](https://goose-dataset.de/) · 组织维护

**面向机器人与深度学习的户外越野分割数据集**

GOOSE（German Outdoor and Offroad Dataset）数据集官方仓库：提供非结构化户外/越野环境中采集的带标注图像数据，覆盖三种机器人平台，数据按 train/test/validation 三分片组织，标注数据覆盖 train 与 validation。仓库包含数据处理与可视化代码、色映射等通用配置工具、针对训练与数据处理的图像/点云工具子目录，以及基线方法的基准测试运行代码；同时用于跟踪数据集相关问题，并附 ICRA 2026 语义分割挑战赛信息与引用说明。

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

- 非结构化户外/越野环境的 2D 语义分割标注数据集
- 数据分 train/test/validation 三分片，附下载脚本
- 提供数据处理、可视化与基线基准测试代码
- 含图像处理与点云处理两个工具子目录

## 适用场景

- 训练和评测户外场景语义分割模型
- 机器人感知研究的数据准备与基准对比
- 下载并可视化 GOOSE 2D 图像数据

## 场景标签

`模型评测` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L20: The German Outdoor and Offroad Dataset (GOOSE) is a modern dataset specification and accompanying off-road datasets
> L22: This repository contains code to process and visualize data and to run benchmarks on different baseline methods.
> L27: The data structure and more in-depth information about the format can be found int the documentation. The data is d

## 星数曲线

```mermaid
xychart-beta
    title "FraunhoferIOSB/goose_dataset 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-24 24 → 2026-12-23 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `299e6ac94cf0` · [字段定义](../../DATASET.md)*
