# ryanfrigo/kalshi-ai-trading-bot

⭐ 675 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ryanfrigo/kalshi-ai-trading-bot) · [官网](https://kalshi-community.vercel.app) · 个人维护

**面向 agent 的 Kalshi 预测市场交易工具包：实测是否跑赢盘口**

基于 Python 3.12 的 Kalshi 预测市场工具包，提供签名 API 客户端、行情摄取、持仓跟踪、SQLite 遥测与 Streamlit 仪表盘。核心机制是边度测量：用 Brier 分数、log-loss、edge-vs-book 与 forward-only 守卫对已结算交易打分，少于 10 笔 forward 结算交易时拒绝给出 edge 结论；测量结果自动派生 Edge Policy，反哺交易门控（阻断亏损类别、 haircut 过自信区间）。以 CLI 原子工具、Claude skill 与 MCP server 形式暴露，trade/close 默认 dry-run。无离线回测命令，需 Kalshi 与 OpenRouter 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Brier/log-loss/edge-vs-book 结算级 edge 测量，gated 与 forward-only 判定
- 测量→派生 Edge Policy→门控下一笔交易的自改进闭环
- 原子 CLI 工具、Claude skill 与 MCP server 的 agent 调用面
- trade/close 默认 dry-run，经风险治理栈路由

## 适用场景

- 检验自己的 Kalshi 交易记录是否有真实 edge
- 让 agent 通过 MCP/CLI 工具以风控门控方式下单
- 为数据驱动型市场（油价/GPU 算力指数等）做快照定价与结算评分

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: An agent-native toolkit for Kalshi whose flagship isn't "an LLM that picks trades" — it's a rigorous, settlement-gr
> L14: Under the hood: a signed Kalshi API client, market-data ingestion, position tracking, SQLite telemetry, a Streamlit
> L146: **MCP server** (`src/mcp_server.py`) — a first-mover Model Context Protocol server. No official Kalshi MCP exists;

## 星数曲线

```mermaid
xychart-beta
    title "ryanfrigo/kalshi-ai-trading-bot 星数(近 14 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13"]
    y-axis "stars" 657 --> 676
    line [658, 659, 660, 662, 664, 665, 666, 667, 666, 667, 668, 672, 673, 675]
```

2026-11-14 658 → 2026-12-13 675（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 low · 依据 README sha `a7d5b2ec434b` · [字段定义](../../DATASET.md)*
