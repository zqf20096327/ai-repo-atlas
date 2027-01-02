# lds051332/Option-Trading-Agent

⭐ 32 · Python · 推送 2026-12-31 · [GitHub](https://github.com/lds051332/Option-Trading-Agent) · [官网](https://option.xdashan.top/) · 个人维护 · 中文 README

**美股短周期轮式策略决策台：给建议不报单**

面向美股个股的短周期（DTE 3–9 天）期权决策工具，覆盖持币卖 put（CSP/牛价差）与持股卖 covered call 两类账本，可选 Web 持仓本记录成交并给出 HOLD/CLOSE/ROLL。流程为筛选期权链→日历门（财报/FOMC 硬跳过）→事件探测→结构化决策，仅输出 SKIP/OPEN 与合约 ID，不下单。数据来自 yfinance 实时期权链，Delta 由链上 IV + Black-Scholes 估算。LLM 用于事件搜索与文案，缺失时可回退启发式，无需 API key 即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持币卖 put 与持股卖 covered call 两条决策管线，DTE 3–9 天
- 财报/FOMC 硬 SKIP、CPI/NFP/PCE 软标签的事件日历门控
- 无需 API key：事件分类与决策可回退启发式
- CLI 输出 markdown 报告，Web 端 SSE 流式展示进度

## 适用场景

- 分析某只美股近期 3–9 天到期的 put 卖出机会
- 对已持有的股票筛选 covered call 合约并跟踪持仓
- 本地或云上部署一个不下单的期权分析台

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A short-dated US-equity **wheel desk**. It recommends. It does not send orders. Try it at https://option.xdashan.top
> L34: - The LLM searches fixed queries for off-calendar gaps (export controls, capex, lawsuits, …)
> L38: - Runs without an API key: event classification and the desk fall back to heuristics

## 星数曲线

```mermaid
xychart-beta
    title "lds051332/Option-Trading-Agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `66da0f87248a` · [字段定义](../../DATASET.md)*
