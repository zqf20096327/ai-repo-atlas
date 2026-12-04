# use-agent-os/agent-os

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的加密货币交易 AI 代理：链上 swap、跨链、DCA 与止损**

开源的 agentic 交易工具：内置 EVM 钱包，私钥以密码加密保存在本地磁盘，签名在本地完成，服务端不持有密钥。支持 Base 与 Robinhood Chain 上的 swap、跨链桥、定时 DCA、价格触发与止盈止损，附带成本与盈亏账本；交易经 AgentOS DEX 执行并收取 20/5 bps 手续费。网关强制执行订单护栏（单笔 100 USD、日上限 1000 USD、5% 价格冲击需审批）。同一助手具备通用 agent 能力：Pilot Router 分层路由、20+ 模型供应商、50+ 技能与 MCP、本地记忆与沙箱。提供 macOS dmg、Windows 便携包、uv 安装与源码构建，需 Python 3.12+。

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

- 私钥本地加密保管，签名在本地完成，网关强制订单护栏
- 支持 Base/Robinhood Chain 的 swap、跨链、DCA 与止盈止损及 Uniswap V4 流动性管理
- Pilot Router 默认用本地小模型分类消息，按消息难度选模型层级
- 提供桌面 App、Web UI、CLI、Telegram/Slack/Discord/Email 多入口

## 适用场景

- 在本地保管私钥的前提下让 AI 代理执行链上交易
- 设置定投与止盈止损策略自动执行
- 通过 Telegram/Slack 等渠道远程下达并审批交易指令

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L95: Trading runs on a general-purpose agent, so the same assistant can research
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04"]
    y-axis "stars" 80 --> 84
    line [83, 81, 81]
```

2026-11-27 83 → 2026-12-04 81（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e3509d58f5f3` · [字段定义](../../DATASET.md)*
