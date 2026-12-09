# JamesTwallin/GridSeis

⭐ 31 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/JamesTwallin/GridSeis) · 个人维护

**从电网频率数据预测碳强度的分析项目与 ESP32 硬件仪表**

基于 NESO 公开的英国电网一秒频率记录，围绕频率与发电结构的关系构建三部分内容：频率行为入门文档、碳强度预测模型分析报告（九页 digest），以及名为 weather house 的硬件仪表——ESP32-S3 通过 20 cm 导线感应 50 Hz 市电场，每秒测频、每 5 分钟生成频谱，由 TensorFlow Lite Micro 在片上运行 13 频段输入的小型神经网络，驱动舵机指示电网清洁程度，全程离线。代码以 Python 脚本组织，固件用 PlatformIO 构建，训练环境独立，数据集全部公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32-S3 片上运行 TensorFlow Lite Micro 网络，完全离线推理
- 基于五年 NESO 数据训练，在未见年份上匹配度 0.74
- 数据集、入门文档与分析报告全部随仓库公开
- 固件含 3D 打印外壳、接线与重训练工具

## 适用场景

- 自制一个离线的电网碳强度指示仪表
- 复现频率信号预测碳强度的模型实验
- 学习电网频率与发电结构的关系分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: 3. **The weather house**: a plug-in gauge that listens to the mains hum on a short wire and runs a small
> L24: last half hour into a spectrum. A small network, trained on five years of NESO data and run on the chip
> L25: with TensorFlow Lite Micro, reads 13 bands of that spectrum, each compared with the board's own last seven
> L86: GridSeis began in 2025 as an XGBoost model predicting carbon intensity from 30-minute spectra of the

## 星数曲线

```mermaid
xychart-beta
    title "JamesTwallin/GridSeis 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-10 31 → 2026-12-09 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `320c949d521a` · [字段定义](../../DATASET.md)*
