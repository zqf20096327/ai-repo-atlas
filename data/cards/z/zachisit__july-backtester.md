# zachisit/july-backtester

⭐ 44 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/zachisit/july-backtester) · 个人维护

**美股策略回测引擎：蒙特卡洛与 Walk-Forward 检验**

面向 Python 3.10+ 的美股股票策略回测引擎：将策略跑在全历史数据上，执行 1,000 路径蒙特卡洛模拟与 Walk-Forward Analysis，输出 Sharpe、Calmar、胜率及相对 SPY/QQQ 的超额表现表格，并生成含权益曲线、回撤图与 VIZ regime 热力图的 PDF 报告。支持分钟/小时级 intraday、point-in-time 无幸存者偏差指数成分池、多种仓位管理；数据源含 Polygon、Norgate、Yahoo Finance、本地 CSV/Parquet，Yahoo 路径免 API key。通过 git clone 加 requirements.txt 安装。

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

- 1,000 路径蒙特卡洛（含 block-bootstrap）与 Walk-Forward Analysis 判定策略有效性
- point-in-time 无幸存者偏差的 S&P 500 / Nasdaq 100 历史成分池回测
- 五种数据源：Polygon、Norgate、Yahoo Finance、本地 CSV/Parquet
- 每次运行输出机器可读的 llm_verdict.json，供 LLM/脚本评估结果

## 适用场景

- 检验美股策略是否存在过拟合（curve-fitting）
- 用无幸存者偏差的历史指数成分做严肃回测
- 在分钟级 bar 上回测 intraday 策略
- 批量对比多组参数回测结果并汇总成 CSV

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: > A professional-grade Python engine for stress-testing US equity strategies with Monte Carlo simulation and Walk-Fo
> L245: ## LLM Verdict

## 星数曲线

```mermaid
xychart-beta
    title "zachisit/july-backtester 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 11 --> 47
    line [14, 15, 16, 17, 20, 24, 25, 26, 27, 30, 31, 36, 38, 39, 38, 40, 41, 42, 43, 44, 44]
```

2026-11-19 14 → 2026-12-18 44（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `dc941964595b` · [字段定义](../../DATASET.md)*
