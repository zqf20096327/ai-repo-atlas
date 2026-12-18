# use-agent-os/agent-os

⭐ 87 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的开源 AI 交易代理：链上兑换/桥接/DCA/止损**

开源、本地优先的 AI 交易代理：持有自管 EVM 钱包，通过 AgentOS DEX 在 Base 与 Robinhood Chain 上执行 swap、桥接、DCA 定投、价格触发与止盈止损，密钥存于本机加密保险库，网关层强制执行订单护栏（单笔 100 USD 上限需审批、日 cap 1,000 USD 等）。同时是通用 agent：Pilot Router 按消息分四级路由模型，支持 20+ 模型提供方、50+ 技能与 MCP、本地记忆与沙箱。提供 macOS 安装包、Windows 便携版、uv 安装与源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机加密保险库保管私钥，签名本地完成，服务端不持有密钥
- 网关强制订单护栏：单笔阈值、日 cap、价格冲击与审批流
- Pilot Router 四级路由，默认本地小模型离线分类
- 支持 20+ 模型提供方与 MCP 工具，可作 stdio MCP server

## 适用场景

- 在 Base/Robinhood Chain 上通过对话执行链上兑换与桥接
- 设置定时 DCA 定投与止损/止盈触发，无需盯盘
- 让 agent 研究代币并定时推送报告到 Telegram/Slack/邮件
- 作为 MCP server 被其他本地 MCP 客户端调用交易工作流

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  AgentOS — The AI agent that trades for you. Your machine, your keys.
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 80 --> 88
    line [83, 81, 82, 84, 85, 86, 87]
```

2026-11-27 83 → 2026-12-18 87（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4632d2c600a2` · [字段定义](../../DATASET.md)*
