# poliakarmai/bybit-ws

⭐ 23 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/poliakarmai/bybit-ws) · [官网](https://t.me/Gridbolbot) · 个人维护

**面向交易者与 AI agent 的 Bybit 合约自动交易引擎**

运行于 Bybit 合约市场的自动交易引擎：以 Bollinger Grid 策略生成 LONG/SHORT 信号，含 9 项指标评分、ML Gate、止损/止盈/追踪/DCA 风险管理，以及 Circuit Breaker、Anti-ludomania、相关性阻断等资金保护机制。对外提供 RPC API（端口 8766）与 MCP Server，供 Claude Desktop/Cursor 等 agent 调用下单与查询工具；支持历史数据回测、Telegram 告警，README 声明可在 $5/月 VPS 上 24/7 运行。文档主要为俄语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bollinger Grid LONG/SHORT 自动交易，含 5 层统一止损与 Auto-TP
- MCP Server 暴露 get_positions/place_entry/backtest_run 等 10 个工具供 AI agent 调用
- 资金保护机制：Circuit Breaker、BlackSwan 告警、Anti-ludomania、Kill Switch
- 支持 paper_trade 历史回测与 Sharpe/最大回撤等指标统计

## 适用场景

- 在 VPS 上 24/7 自动运行 Bybit 合约网格策略并接收 Telegram 告警
- 通过 MCP 让 Claude Desktop/Cursor 里的 agent 查询持仓、扫描市场、执行下单
- 用自有参数在历史数据上做 paper trading 回测
- 交易者或信号提供方通过 RPC API 集成自有模型与客户端

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L17: - Находит точки входа по Bollinger Bands + 9-метричному AI-скорингу
> L73: `bybit-ws` — не библиотека, а движок; MCP-сервер — тонкая обёртка над его RPC.
> L126: - **MCP Server** для AI-агентов (Claude Code, Hermes, Codex)

## 星数曲线

```mermaid
xychart-beta
    title "poliakarmai/bybit-ws 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-24", "2026-12-26"]
    y-axis "stars" 21 --> 24
    line [22, 23, 22, 23, 23]
```

2026-11-27 22 → 2026-12-26 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e0abc3640ef7` · [字段定义](../../DATASET.md)*
