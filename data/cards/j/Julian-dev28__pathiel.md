# Julian-dev28/pathiel

⭐ 36 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Julian-dev28/pathiel) · [官网](https://julian-dev28.github.io/pathiel/) · 个人维护

**让 Claude 通过 MCP 在 Hyperliquid 交易永续合约的工具**

开源的 Hyperliquid MCP server 与 Claude Code 插件，提供 30 个工具：读取永续合约行情、订单簿、资金费与账户持仓，并通过 place_bracket 下单。每笔订单为带入场、止损、止盈的 bracket 单，默认风控为 3 倍杠杆、每笔 1% 权益。无密钥时只读，添加 API 钱包后可实盘，支持 testnet。提供原油、金属、S&P 500 与 HYPE 的 desk briefs。面向使用 Claude Code/Claude Desktop/Cursor 等 MCP 客户端的交易者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个 MCP 工具，覆盖行情读取、账户读取、风控头寸计算与下单
- 每笔订单强制 bracket 结构：入场、止损、止盈一体，拒绝低于 2R 的单
- 无密钥即只读，API 钱包密钥只能交易不能提现
- 七个订单工具标记为 destructive，Claude Code 每次实盘调用前询问

## 适用场景

- 在 Claude Code 中研究 Hyperliquid 永续市场行情与资金费
- 让 Claude 按预设风控参数代为计算头寸并下单
- 用 testnet 与模拟资金练习交易流程
- 获取原油、贵金属等 desk briefs 作为研究起点

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: pathiel is a free, open-source Hyperliquid MCP server and Claude Code plugin: 30 tools that read Hyperliquid perpet
> L90: pathiel is two MCP servers that speak stdio, so anything that runs MCP can use them: Claude Code, Claude Desktop, C
> L162: `scripts/pathiel-mcp-server.py` lists 30 tools over stdio to a plugin

## 星数曲线

```mermaid
xychart-beta
    title "Julian-dev28/pathiel 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-11"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-13 36 → 2026-12-11 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1877ad791c84` · [字段定义](../../DATASET.md)*
