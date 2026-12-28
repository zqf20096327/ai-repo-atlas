# zachisit/july-backtester

⭐ 50 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zachisit/july-backtester) · 个人维护

**美股量化策略回测引擎：Monte Carlo 与 Walk-Forward 检验策略有效性**

以 Python 库/CLI 形式运行的美股策略回测引擎：对全历史数据执行策略回测，生成 1,000 路径 Monte Carlo 模拟与 Walk-Forward Analysis，输出含 Sharpe、Calmar、胜率、MC Score、WFA 判定及 SPY/QQQ 超额表现的汇总表与 PDF 报告。支持时点无幸存者偏差指数成分宇宙、块自助法、多种仓位管理、1H/4H/5m/15m/30m 日内回测、数据质量校验与 ML 就绪的交易导出。数据源支持 Polygon、Norgate、Yahoo Finance、Databento、本地 CSV/Parquet，其中 Yahoo Finance 免费无需 API key。安装方式为 git clone 后 pip 安装依赖。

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

- 1,000 路径 Monte Carlo（含块自助法）与 Walk-Forward Analysis 输出 WFA 判定
- 时点（point-in-time）S&P 500 / Nasdaq 100 成分宇宙，剔除幸存者偏差
- 支持 Polygon、Norgate、Yahoo、Databento、本地 CSV/Parquet 五类数据源
- PDF tearsheets 含权益曲线、回撤、R-Multiple 直方图与 VIX 状态热力图

## 适用场景

- 在部署前检验美股策略是否存在曲线拟合
- 用无幸存者偏差的历史指数成分做组合回测
- 在小时/分钟级数据上回测日内策略
- 导出交易数据供机器学习流程使用

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: Tests trading strategies against full historical US equity data, runs 1,000-path Monte Carlo simulation and Walk-For
> L13: Supports Polygon, Norgate, Yahoo Finance, Databento, local CSV, and local Parquet. Free to run against Yahoo Financ

## 星数曲线

```mermaid
xychart-beta
    title "zachisit/july-backtester 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 24 --> 52
    line [26, 27, 30, 31, 36, 38, 39, 38, 40, 41, 42, 43, 44, 45, 47, 49, 50, 50]
```

2026-11-29 26 → 2026-12-28 50（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4648c25f24fe` · [字段定义](../../DATASET.md)*
