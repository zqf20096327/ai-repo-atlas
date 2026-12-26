# PhaCod/ZoneTradingApp-OSS

⭐ 8 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/PhaCod/ZoneTradingApp-OSS) · 个人维护

**本地优先多资产量化交易工作站与 AI 交易助手**

面向交易者、量化研究者与 AI agent 开发者的本地优先、非托管交易平台：提供 React 多窗格图表与 Pine v6 兼容脚本引擎、事件驱动 Python 量化运行时（回测/模拟/实盘同码）、多券商执行连接器（加密货币、美股、越南股票与期货、商品、外汇等），并内置风险门控的 AI 图表助手与 MCP 服务器，可接入 Claude Desktop、Cursor、Codex。Agent 自主执行默认需人工批准，密钥以加密本地保管库存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件驱动运行时：TestClock/LiveClock、消息总线、OMS 与 SQLite WAL 崩溃恢复
- Pine v6 兼容脚本引擎与 AST 沙箱，StrategySpec 一键编译为 Pine
- 覆盖加密、美股、越南市场、商品、期货、外汇的多券商连接器
- AI Chart Assistant 与 stdio/HTTP MCP 服务器，集成 Claude Desktop/Cursor/Codex

## 适用场景

- 本地部署多资产图表与回测工作台
- 将交易策略通过 MCP 接入 Claude Desktop 等客户端
- 对接越南股票与 VN30F 期货券商进行量化交易
- 用蒙特卡洛与 Walk-Forward 诊断检验策略过拟合

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: **ZoneTrading** is a local-first, non-custodial trading workstation and quantitative systems platform built for tra
> L29: - **AI Chart Assistant & MCP Server (`/agent-console`, `mcp/zonetrading-mcp`)**: Interactive SSE Strategy Interview

## 星数曲线

```mermaid
xychart-beta
    title "PhaCod/ZoneTradingApp-OSS 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-24 7 → 2026-12-26 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b325cef48513` · [字段定义](../../DATASET.md)*
