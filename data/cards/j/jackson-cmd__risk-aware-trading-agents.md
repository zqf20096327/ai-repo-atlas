# jackson-cmd/risk-aware-trading-agents

⭐ 570 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jackson-cmd/risk-aware-trading-agents) · [官网](https://jackson-cmd.github.io/risk-aware-trading-agents/) · 组织维护 · 中文 README

**面向量化研究者的美股 LLM 交易智能体基准与回测工具包**

以 Python 包（PyPI 0.11.1，Python 3.10+）交付的交易智能体框架与基准：核心机制是新闻按发布分钟重放、订单次日开盘成交，消除按日历日期拼接造成的未来信息泄漏，并在每次研究运行后做 look-ahead 检查。附带公开 LLM 交易智能体排行榜（rta-bench-1）、2020/2022/2026 三段冻结点位数据（价格、VIX、新闻，含 SHA-256 清单）、MCP 服务器，以及接入 10 家券商的模拟/实盘交易；默认模拟盘，实盘需三重显式开关。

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

- 新闻按发布分钟重放并下单于次日开盘，消除 look-ahead 偏差
- 每次研究运行附带 look-ahead 检查（截断日后随机替换验证）
- 公开 LLM 交易智能体排行榜，仅排名模型训练截止日后的交易日
- MCP 服务器支持让 Claude/Codex/Gemini 按自然语言描述生成并测试策略

## 适用场景

- 用带发布时间戳的历史新闻做无未来函数的回测
- 把自研 LLM 交易智能体提交到公开排行榜评测
- 通过 Alpaca 等券商做模拟盘交易并每日运行多个智能体
- 用自然语言让 AI 助手编写并回测自定义策略

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L1: Risk-Aware Trading Agents · 风险感知交易智能体: a benchmark and leaderboard for LLM trading agents with news replayed by the 
> L32: - **A public leaderboard of LLM trading agents.** Llama, GPT, Claude and Gemini trade the 2020 crash, the 2022 bear
> L94: Let it trade a frozen period (2026, 2022 or 2020) one decision at a time with `riskaware research trade --llm ...`,

## 星数曲线

```mermaid
xychart-beta
    title "jackson-cmd/risk-aware-trading-agents 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 320 --> 592
    line [342, 368, 424, 471, 480, 483, 484, 497, 503, 512, 519, 524, 528, 534, 540, 544, 549, 550, 552, 553, 555, 557, 561, 566, 570]
```

2026-11-21 342 → 2026-12-20 570（+228）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4814e7392d16` · [字段定义](../../DATASET.md)*
