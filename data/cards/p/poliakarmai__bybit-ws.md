# poliakarmai/bybit-ws

⭐ 22 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/poliakarmai/bybit-ws) · [官网](https://t.me/Gridbolbot) · 个人维护

**Bybit 合约 24/7 自动交易引擎，供交易者与 AI agent 接入**

运行在 VPS 上的 Python 自主交易引擎：以布林带网格策略在日线级别自动开 LONG/SHORT，配合 9 指标评分、统一止损/止盈与 DCA 管理仓位；内置熔断、BlackSwan、反赌块、相关性拦截等资金保护机制，以及 Thompson Sampling、漂移检测、应力测试等自学习组件。对外暴露 RPC API（端口 8766）与 MCP Server，供 AI agent 调用查询与下单；支持 Telegram 告警、历史数据回测与纸面交易。需 Bybit API 密钥与最低入金，README 声明交易最高 10x 杠杆、可能损失全部本金。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Bollinger Grid LONG/SHORT 自动交易，含统一止损（5 机制优先级）与 ATR 自适应止盈
- MCP Server + RPC API：提供 get_positions、scan_market、place_entry 等 agent 工具
- 资金保护机制：Circuit Breaker、BlackSwan、Anti-ludomania、泵检测、Kill Switch
- 基于历史数据的 paper trade 回测，输出 Sharpe、最大回撤、profit factor 等指标

## 适用场景

- 把策略放在 5 美元/月的 VPS 上 24/7 自动交易 Bybit 合约
- 让 Claude/Cursor 等 agent 通过 MCP 查询仓位、扫市场、下单
- 在自己的参数上跑 90 天回测验证策略
- 作为信号提供方通过 RPC 给客户端推送信号

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L17: - Находит точки входа по Bollinger Bands + 9-метричному AI-скорингу
> L92: Инструменты: `get_positions`, `get_risk_status`, `scan_market`, `place_entry`, `get_metrics`,
> L126: - **MCP Server** для AI-агентов (Claude Code, Hermes, Codex)

## 星数曲线

```mermaid
xychart-beta
    title "poliakarmai/bybit-ws 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-30", "2026-12-02", "2026-12-20"]
    y-axis "stars" 21 --> 24
    line [23, 22, 23, 22, 22]
```

2026-11-21 23 → 2026-12-20 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `cb9793415d64` · [字段定义](../../DATASET.md)*
