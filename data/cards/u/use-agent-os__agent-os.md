# use-agent-os/agent-os

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地运行的 AI 交易代理：链上兑换/跨链/DCA/止损**

开源的本地优先加密货币交易代理：持有本地加密保管的 EVM 钱包，通过内置 AgentOS DEX 在 Base 与 Robinhood Chain 上执行兑换、跨链、DCA 定投、价格触发与止盈止损，并经 0x 与 Uniswap 报价；网关层强制执行单笔阈值、每日上限、价格影响等护栏，签名在本地完成。同时是通用 agent：内置 Pilot Router 分层路由消息、支持 20+ 模型提供商、50+ 技能与 MCP、本地记忆与沙箱，可通过桌面应用、CLI、Telegram 等多入口使用。提供 macOS dmg、Windows 便携包、uv 安装与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地加密保管钱包，签名在本地完成，服务端不持钥
- 网关强制护栏：单笔 100 USD 阈值、每日 1,000 USD 上限、5% 价格影响审查
- Pilot Router 本地小模型分层路由，支持 20+ 模型提供商与降级回退
- 可作为 stdio MCP server 供其他 MCP 客户端调用，并提供 OpenClaw/Hermes 迁移命令

## 适用场景

- 让 AI 代理在 Base 链上按指令自动执行兑换与跨链
- 设置每周定投与跌破卖出触发，无需盯盘
- 以本地优先方式管理自己的交易私钥与风险上限
- 把 AgentOS 接入自己的 MCP 客户端复用其会话工作流

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 80 --> 88
    line [83, 81, 82, 84, 85, 86, 87, 86, 86]
```

2026-11-27 83 → 2026-12-24 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `efc985869107` · [字段定义](../../DATASET.md)*
