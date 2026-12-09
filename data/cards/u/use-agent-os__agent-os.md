# use-agent-os/agent-os

⭐ 82 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的加密货币交易 AI agent：swap/桥接/DCA/止损**

开源、本地优先的交易 agent：持有本机加密钱包，通过 AgentOS DEX 在 Base 和 Robinhood Chain 上执行 swap、桥接、DCA 定投、价格触发与止盈止损，私钥存于本机加密保险库，网关强制执行每单/每日限额与滑点护栏。同一 assistant 也是通用 agent，支持 20+ LLM 提供商、50+ 技能与 MCP 工具、本地记忆与沙箱隔离。提供 macOS dmg、Windows 便携包、uv 终端安装与源码构建，含 CLI、桌面端、Web UI 等多个入口。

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

- 私钥存本机加密保险库，签名在本地完成，服务端不持钥
- 网关强制护栏：单笔 100 USD 需审批、每日 1,000 USD 上限、5% 价格冲击阈值
- Pilot Router 按消息分级路由模型，默认小模型可离线运行
- 20+ LLM 提供商与 50+ 技能/MCP 工具，可作 stdio MCP server 供其他客户端调用

## 适用场景

- 在 Base/Robinhood Chain 上用自然语言或 CLI 执行代币 swap 与桥接
- 设置无人值守的 DCA 定投和止盈止损触发单
- 为每笔钱包交易追踪成本基础与盈亏账本
- 把交易能力通过 MCP 接入其他本地 agent 客户端

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  AgentOS — The AI agent that trades for you. Your machine, your keys.
> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09"]
    y-axis "stars" 80 --> 84
    line [83, 81, 82]
```

2026-11-27 83 → 2026-12-09 82（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e6ae2a648db9` · [字段定义](../../DATASET.md)*
