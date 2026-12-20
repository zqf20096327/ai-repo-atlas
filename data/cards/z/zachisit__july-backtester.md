# zachisit/july-backtester

⭐ 44 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/zachisit/july-backtester) · 个人维护

**美股策略回测引擎：蒙特卡洛与 Walk-Forward 验证**

面向美股股票策略的 Python 回测引擎：对全历史数据运行策略，执行 1,000 路径蒙特卡洛模拟与 Walk-Forward Analysis 以区分真实收益与曲线拟合，输出含 Sharpe、Calmar、胜率、MC Score、WFA 判定与 SPY/QQQ 超额表现的汇总表，并生成 PDF tearsheet（净值曲线、回撤、R-Multiple 直方图、VIX 状态热图）。支持日内 K 线、时点无幸存者偏差的指数成分股宇宙、高级仓位管理、数据质量校验及 ML 就绪的交易导出。MIT 许可，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,000 路径蒙特卡洛（含块自助法）与 Walk-Forward Analysis
- 时点无幸存者偏差的 S&P 500 / Nasdaq 100 成分股宇宙
- 五个数据源：Polygon、Norgate、Yahoo Finance、本地 CSV、本地 Parquet
- @register_strategy 装饰器注册策略，引擎自动发现运行

## 适用场景

- 在提交实盘前对策略做蒙特卡洛与滚动前推验证
- 用无幸存者偏差的时点指数成分回测指数组合
- 通过 hourly/分钟级 K 线做日内策略回测
- 导出交易数据供机器学习流程使用

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: > A professional-grade Python engine for stress-testing US equity strategies with Monte Carlo simulation and Walk-Fo
> L9: Tests trading strategies against full historical US equity data, runs 1,000-path Monte Carlo simulation and Walk-For

## 星数曲线

```mermaid
xychart-beta
    title "zachisit/july-backtester 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 14 --> 46
    line [16, 17, 20, 24, 25, 26, 27, 30, 31, 36, 38, 39, 38, 40, 41, 42, 43, 44, 44]
```

2026-11-21 16 → 2026-12-20 44（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `0488cc0fc0b0` · [字段定义](../../DATASET.md)*
