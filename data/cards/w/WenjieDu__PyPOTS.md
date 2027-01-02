# WenjieDu/PyPOTS

⭐ 2,110 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/WenjieDu/PyPOTS) · [官网](https://pypots.com) · 个人维护

**面向科研的缺失值时间序列分析 Python 工具箱**

PyPOTS 是开源 Python 工具箱，针对部分观测（含缺失值/不规则采样）的真实时间序列，提供 50+ 模型的统一 API，覆盖插补、预测、分类、聚类、异常检测与表示学习六类任务。基于 PyTorch 构建，支持缺失值感知训练、HDF5 惰性加载、Optuna 调参与 DDP/混合精度加速；模型动物园含经典方法、深度网络、LLM 模型与时间序列基础模型。需 Python 3.10+，通过 PyPI、Conda、Docker 或源码安装，附 BSD-3 许可与 arXiv 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 模型统一 API，覆盖六类时间序列任务
- 原生支持缺失值输入，无需先验插补
- 支持 CPU/NVIDIA CUDA/Ascend NPU 加速与多卡训练
- 提供 TSDB/PyGrinder/BenchPOTS 生态配套工具

## 适用场景

- 对含缺失值的工业/医疗传感器数据做插补
- 在不完整时序数据上训练分类或聚类模型
- 批量对比多种时序模型并做超参优化

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L60: PyPOTS (pronounced "Pie Pots") is an open-source Python toolbox for time series analysis, offering
> L61: **50+ models and methods with unified APIs** for imputation, forecasting, classification, clustering, anomaly detec
> L86: - **Hardware acceleration:** CPU, NVIDIA CUDA GPUs, and Ascend NPUs; multi-device training via PyTorch DistributedD

## 星数曲线

```mermaid
xychart-beta
    title "WenjieDu/PyPOTS 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2100 --> 2111
    line [2102, 2101, 2102, 2104, 2105, 2106, 2107, 2110, 2110]
```

2026-12-03 2,102 → 2027-01-02 2,110（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `68c9e1b33f8c` · [字段定义](../../DATASET.md)*
