# Abolfazlrwm/forecastforge

⭐ 6 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Abolfazlrwm/forecastforge) · [官网](https://abolfazlrwm.github.io/forecastforge/) · 个人维护

**给数据/量化开发者用的防泄漏时间序列预测与回测库**

Python 3.12+ 的时序预测库（MIT，BETA）：数据摄取（合成数据、CSV/Parquet、可选 Yahoo Finance）、七种因果特征变换与防泄漏测试、4 个无依赖基线加 ETS/ARIMA/LightGBM 可选预测器、带 gap embargo 的 walk-forward 回测器、MAE/RMSE/sMAPE/MASE/方向准确率指标、无状态 HTTP 服务 API、批式漂移与性能监控（webhook 告警）、实验跟踪与模型注册表及十命令 CLI。结果确定性可复现；TLS/限流/横向扩展留待外部部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 泄漏安全的 walk-forward 回测器（扩展/滚动窗口、gap embargo、逐折输出）
- 七种因果特征变换配套防泄漏测试套件
- 批式 PSI 漂移与性能监控，webhook 告警
- 确定性基准与实验跟踪 + 模型注册表

## 适用场景

- 金融价格类序列做无泄漏的滚动回测
- 生产环境监控预测模型的漂移与退化
- 需要可复现实验记录与模型版本管理的预测管线
- 通过 HTTP API 把训练好的预测器提供给下游

## 场景标签

`金融量化` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L22: > leakage-safe feature engineering framework, a forecaster interface with
> L23: > four baselines and three optional models, a walk-forward backtester, the
> L207: - **Forecasting models** (`forecastforge.models`):
> L217: - **Evaluation** (`forecastforge.evaluation`):

## 星数曲线

```mermaid
xychart-beta
    title "Abolfazlrwm/forecastforge 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `933468e40398` · [字段定义](../../DATASET.md)*
