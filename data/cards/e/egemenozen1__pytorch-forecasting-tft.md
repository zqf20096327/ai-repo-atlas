# egemenozen1/pytorch-forecasting-tft

⭐ 21 · Jupyter Notebook · 推送 2026-10-27 · [GitHub](https://github.com/egemenozen1/pytorch-forecasting-tft) · [官网](https://egemenozen1.github.io/projects/pytorch-forecasting-tft/) · 个人维护

**用 TFT 预测未来 24 小时 CO 浓度的可复现实验项目**

基于 UCI 空气质量数据集（2004-2005 年小时级观测）的时间序列预测项目：用前 168 小时数据预测未来 24 小时 CO 浓度，模型采用 PyTorch Forecasting 库的 TemporalFusionTransformer 实现（非自建架构）。提供数据校验、训练、按验证损失选 checkpoint、测试集评估的完整流水线，输出机器可读指标、逐 horizon 指标、预测 CSV 与图表，并与持久性基线对比；README 同时报告区间校准不足、聚合 R² 为负等局限。面向科研/求职作品集场景，通过 git clone + venv 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 168 小时编码、24 小时多 horizon 预测，输出 0.1/0.5/0.9 分位数
- 与持久性基线的留出集对比评估（MAE/RMSE/R²）
- 固定种子、按时间顺序切分、防泄漏处理的可复现流水线
- 输出逐 horizon 指标、预测明细 CSV 与可执行的 Jupyter 笔记本

## 适用场景

- 复现或学习 TFT 多步时间序列预测实验流程
- 作为时间序列预测项目的作品集参考实现
- 了解防数据泄漏的时间序列评估方法与基线对比

## 场景标签

 · 领域:科研/环境数据预测

## 证据(README 行号)

> L3: This project forecasts the next 24 hourly carbon-monoxide measurements from the
> L5: `TemporalFusionTransformer` implementation in
> L9: The repository is designed as a reproducible portfolio experiment: preprocessing,

## 星数曲线

```mermaid
xychart-beta
    title "egemenozen1/pytorch-forecasting-tft 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-02 21 → 2026-12-03 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `09bed4b98af7` · [字段定义](../../DATASET.md)*
