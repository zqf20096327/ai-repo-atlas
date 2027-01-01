# sktime/pytorch-forecasting

⭐ 5,041 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sktime/pytorch-forecasting) · [官网](https://pytorch-forecasting.readthedocs.io/) · 组织维护

**给数据科学家与研究者提供基于 PyTorch 的时间序列预测高级 API 库**

基于 PyTorch 的时间序列预测包，提供高级 API 并借助 PyTorch Lightning 支持 CPU、单卡与多 GPU 训练及 TensorBoard 自动日志。内置 TimeSeriesDataSet 数据集类处理变量变换、缺失值与随机子采样，提供多种神经网络架构（TFT、N-BEATS、N-HiTS、DeepAR、PatchTST、LSTM/GRU、MLP 基线）、多步预测指标与 optuna 超参调优。v2 处于 beta 阶段且 API 不稳定，README 建议生产管线使用 v1。面向专业研究人员与初学者双受众。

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

- 内置多种时序网络架构：TFT、N-BEATS、N-HiTS、DeepAR、PatchTST 及 LSTM/GRU/MLP 基线
- 基于 PyTorch Lightning，CPU/单 GPU/多 GPU 开箱即用训练
- TimeSeriesDataSet 抽象处理缺失值、变量变换与多历史长度
- 支持 optuna 超参数调优与 opt-in MQF2 多元分位数损失

## 适用场景

- 用神经网络对业务数据做多步时间序列预测
- 为预测模型寻找可解释性输出与依赖图
- 科研中对多种预测架构做基准比较
- 用 optuna 自动调优预测模型超参数

## 场景标签

 · 领域:数据科学/机器学习

## 证据(README 行号)

> L3: _PyTorch Forecasting_ is a PyTorch-based package for forecasting with state-of-the-art deep learning architectures. 
> L20: PyTorch Forecasting aims to ease state-of-the-art timeseries forecasting with neural networks for real-world cases 
> L32: The package is built on pytorch-lightning to allow training on CPUs, single and multiple GPUs out-of-the-box.

## 星数曲线

```mermaid
xychart-beta
    title "sktime/pytorch-forecasting 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5013 --> 5043
    line [5015, 5016, 5018, 5019, 5020, 5022, 5028, 5030, 5031, 5034, 5035, 5036, 5037, 5038, 5039, 5038, 5039, 5041]
```

2026-12-03 5,015 → 2027-01-01 5,041（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fcb9335ec984` · [字段定义](../../DATASET.md)*
