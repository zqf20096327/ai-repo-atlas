# use-agent-os/agent-os

⭐ 89 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的开源 AI 交易代理：链上换币/跨链/DCA/止损**

开源的加密交易代理，持有本机 EVM 钱包，通过 AgentOS DEX 在 Base 与 Robinhood Chain 上执行 swap、bridge、DCA 计划、价格触发与止盈止损；密钥存于本地加密 vault，网关按订单阈值/日上限/价格冲击等 guardrail 强制限额，大额订单需人工批准。同时是通用 agent：内置 Pilot Router 分级选模型、20+ LLM provider、50+ 技能与 MCP、本地 Markdown 记忆、沙箱隔离、多渠道入口（桌面/CLI/Telegram 等）。费用方面 swap 20 bps、bridge 5 bps，其余功能免费。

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

- 本地签名：密钥不出机器，DEX 返回未签名 calldata
- 网关强制 guardrail（单笔/日上限/价格冲击），大额需人工批准
- 20+ LLM provider 可切换，默认 OpenRouter，含本地小模型路由
- 可作为 stdio MCP server 被其他 MCP 客户端调用

## 适用场景

- 在 Base 链上用自然语言下单做换币与跨链
- 设置每周定投与止盈止损计划自动执行
- 让通用 agent 做代币调研并定时推送报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  AgentOS — The AI agent that trades for you. Your machine, your keys.
> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 80 --> 90
    line [81, 82, 84, 85, 86, 87, 86, 87, 88, 89]
```

2026-12-03 81 → 2027-01-01 89（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4a051ff043ba` · [字段定义](../../DATASET.md)*
