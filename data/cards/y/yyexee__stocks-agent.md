# yyexee/stocks-agent

⭐ 200 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yyexee/stocks-agent) · 个人维护 · 中文 README

**美股 LLM 交易智能体的基准测试与排行榜工具**

以分钟级发布时间重放新闻的 LLM 交易智能体基准与排行榜，同时是一套美股交易智能体工具：按 VIX 与 FOMC/CPI 日历划分市场状态、回调买入并核验财报、保留 30% 现金下限、模拟盘与 10 家券商实盘对接。提供 dashboard、CLI、MCP 服务器与 Python 库四种用法，内置 2020、2022、2026 三个冻结市场用于可复现研究，每次回测附带前瞻性检查；默认模拟盘，实盘需三个显式开关。新闻标题因授权限制需自备（SEC 8-K、自有 news API 或 CSV）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 新闻按发布分钟重放、订单次日开盘成交，回测带前瞻性检查
- 三个冻结市场（2020 崩盘、2022 熊市、2026）与公开排行榜
- 通过 MCP 让 Claude/Codex/Gemini 把自然语言策略写成代码并测试
- Dashboard、CLI、MCP、Python 库四种用法，中英双语

## 适用场景

- 研究 LLM 交易智能体并提交排行榜
- 在模拟盘上先并行跑几套策略再考虑实盘
- 用自然语言描述策略让 AI 写成代码并回测
- 做无未来信息泄漏的新闻驱动回测研究

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L3: Risk-Aware Trading Agents · 风险感知交易智能体: a benchmark and leaderboard for LLM trading agents with news replayed by the 
> L10: **The same package is also a set of AI trading agents for US stocks that check the macro calendar, the fear index a
> L57: - You **study LLM trading agents** and need data and a setup that others can repeat: three frozen markets (the 2020

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/stocks-agent 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 219
    line [9, 103, 200, 199, 200, 200]
```

2026-12-16 9 → 2026-12-25 200（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `be143641a311` · [字段定义](../../DATASET.md)*
