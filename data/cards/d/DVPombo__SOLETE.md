# DVPombo/SOLETE

⭐ 32 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/DVPombo/SOLETE) · 个人维护

**面向新能源研究者的 SOLETE 数据集质控与预测工具包**

SOLETE 项目的统一仓库，包含两部分：其一为数据清洗与质量控制管线，将 15 个月、1 秒分辨率的同址风电+光伏+气象原始记录处理为 v4 发布版（10 个文件，覆盖 1sec/1min/5min/60min 的 hdf5/parquet 格式），每处修正以 11 种 QC 代码标记且可按列排除；其二为在其上构建的机器学习预测教学/基准平台，提供 RF、SVM、CNN、LSTM、CNN-LSTM 及 persistence/climatology 基线，含固定数据划分的基准榜、5 个入门笔记本与 MATLAB/R 加载脚本。数据文件从 Figshare 下载，需 Python 3.13 及 requirements.txt 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 清洗管线将原始 1 秒数据转为 v4 发布版，修正以 11 种 QC 代码标记且可按列排除
- 提供 RF/SVM/CNN/LSTM/CNN-LSTM 及 persistence/climatology 预测基线与固定划分基准
- 5 个入门笔记本附小样本数据，支持 Colab 在线运行
- 提供 MATLAB/R 数据加载脚本

## 适用场景

- 下载并浏览 SOLETE 风光同址发电数据及其质量标志
- 学习时间序列预测的入门训练流程
- 复现或扩展已发布的预测基准结果
- 在 MATLAB/R 中加载 hdf5 数据

## 场景标签

 · 领域:能源/科研数据与基准

## 证据(README 行号)

> L12: **This repository is the one-stop home of the whole SOLETE project**: the cleaning and quality-control pipeline beh
> L22: 1. **The Cleaning & Quality-Control (QC) Pipeline** (`dataset/` + the core `solete/{paths,h5io,qc_codes,qc,expansio
> L23: 2. **The Forecasting Platform** (`solete/{preprocessing,modeling,postprocess,metrics,dataset.py}` + `benchmarks/` +

## 星数曲线

```mermaid
xychart-beta
    title "DVPombo/SOLETE 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-25 29 → 2026-12-24 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `688734c0f04b` · [字段定义](../../DATASET.md)*
