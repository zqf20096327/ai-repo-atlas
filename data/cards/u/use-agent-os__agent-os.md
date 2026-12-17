# use-agent-os/agent-os

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地运行的加密货币交易 AI agent：swap/桥接/DCA/止损**

开源的 agentic trading 系统，agent 持有自己的 EVM 钱包，在 Base 和 Robinhood Chain 上执行 swap、跨链桥接、DCA 计划、价格触发与止盈止损，并支持 Uniswap V4 流动性头寸管理。密钥存于本机密码加密保险库，签名在本地完成；网关强制执行每单 100 美元审批阈值、每日 1,000 美元上限等护栏。内置 Pilot Router 按消息分派到多档模型，提供 20+ LLM 供应商接入、50+ 技能与 MCP 服务、本地嵌入检索记忆与 SQLite 会话。提供 Mac dmg、Windows 便携包、uv 安装与源码构建。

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

- 本机加密保险库存密钥，签名本地完成，服务端不持有密钥
- 网关强制护栏：单笔审批阈值、每日上限、价格冲击限制
- 20+ LLM 供应商可切换（OpenRouter 为默认），带故障回退
- 可作 stdio MCP server 供其他 MCP 客户端调用

## 适用场景

- 在 Base 链上用自然语言让 agent 执行代币 swap
- 设置每周定投并在达到价格条件时自动止盈止损
- 让 agent 定时研究代币并通过 Telegram/Slack 发送报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop
> L135: |AgentOS for Mac|macOS users|macOS 13 or newer|

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 80 --> 87
    line [83, 81, 82, 84, 85, 86, 86]
```

2026-11-27 83 → 2026-12-17 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0b229ca373cd` · [字段定义](../../DATASET.md)*
