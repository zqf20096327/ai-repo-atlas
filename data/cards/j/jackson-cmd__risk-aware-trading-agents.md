# jackson-cmd/risk-aware-trading-agents

⭐ 549 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/jackson-cmd/risk-aware-trading-agents) · [官网](https://jackson-cmd.github.io/risk-aware-trading-agents/) · 个人维护 · 中文 README

**面向美股个人交易与研究的 LLM 交易智能体及防未来函数回测基准**

提供两部分功能：一是防偷看的新闻回测——每条新闻按发布分钟重放、订单按次日开盘成交，附三个冻结市场（2020、2022、2026）的价格/VIX/新闻点位数据与每次运行的 look-ahead 检查，结果公开为 rta-bench-1 排行榜；二是一组美股交易智能体，检查宏观日历、VIX 与交叉验证的新闻后下单，带 30% 现金下限与确定性风控，默认纸面交易，实盘需三次显式开关。通过 dashboard、CLI、MCP server 与 Python 四种方式使用，新闻数据需自备（许可原因不随包分发）。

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

- 新闻按发布分钟重放的回测与逐次 look-ahead 检查
- 三个冻结市场数据集（2020 股灾、2022 熊市、2026）供研究复现
- MCP server 与 Claude Desktop 扩展（.mcpb）一键接入
- 默认纸面交易，风控由确定性 risk manager 终审

## 适用场景

- 用自备新闻源做不含未来函数的美股策略回测
- 向公开 LLM 交易智能体排行榜提交并复现实验
- 多策略并行纸面交易并每日对照 SPY 排名
- 用 Claude/Codex/Gemini 以自然语言描述策略并生成回测代码

## 场景标签

`模型评测` `金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Risk-Aware Trading Agents · 风险感知交易智能体: a benchmark and leaderboard for LLM trading agents with news replayed by the 
> L5: Most news backtests join headlines to prices by calendar date, so a headline published after the close is traded at 
> L7: **The same package is also a set of AI trading agents for US stocks that check the macro calendar, the fear index an

## 星数曲线

```mermaid
xychart-beta
    title "jackson-cmd/risk-aware-trading-agents 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 599
    line [44, 108, 121, 147, 203, 225, 242, 286, 342, 368, 424, 471, 480, 483, 484, 497, 503, 512, 519, 524, 528, 534, 540, 544, 549, 549]
```

2026-11-12 44 → 2026-12-11 549（+505）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `269ce6365e3b` · [字段定义](../../DATASET.md)*
