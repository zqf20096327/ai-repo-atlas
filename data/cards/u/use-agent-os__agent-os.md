# use-agent-os/agent-os

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的开源 AI 交易代理：链上兑换、跨桥、定投与止损**

一个开源、本地优先的 AI 交易代理：持有本地加密保险库中的 EVM 钱包，通过 AgentOS DEX 在 Base 与 Robinhood Chain 上执行兑换、跨链、DCA 定投、价格触发与止盈止损，密钥本地签名、网关强制执行订单限额（单笔 100 美元、每日 1000 美元默认上限），大额订单需人工批准。底层是通用 agent：Pilot Router 按消息分四档选模型，默认本地小模型，支持 20+ 模型供应商与 50+ 技能、MCP 服务端、Markdown 本地记忆与沙箱工具执行。提供 macOS 安装包、Windows 便携版、uv 安装与源码构建。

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

- 本地加密保险库保管密钥，网关强制执行订单限额与人工批准
- Pilot Router 按消息复杂度分四档选模型，默认离线本地小模型
- 支持 20+ LLM 供应商与 50+ 技能，可作为 stdio MCP 服务器被其他客户端调用
- 提供 DCA、价格触发、止盈止损等定时执行的交易指令与钱包成本/PnL 账本

## 适用场景

- 用自然语言让 AI 代理在 Base 链上执行代币兑换与跨链
- 设置每周定投和跌破即卖的价格触发策略
- 在桌面端或 CLI 中自己下达并审批交易订单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  AgentOS — The AI agent that trades for you. Your machine, your keys.
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 80 --> 88
    line [83, 81, 82, 84, 85, 86, 87, 86, 86]
```

2026-11-27 83 → 2026-12-21 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3f2c3445f032` · [字段定义](../../DATASET.md)*
