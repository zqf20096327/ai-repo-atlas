# use-agent-os/agent-os

⭐ 83 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的开源 AI 交易代理：聊天下单、DCA、止损，密钥不出本机**

在桌面端/CLI 运行的开源 AI 交易代理：持有本地加密保险库中的 EVM 钱包，在 Base 与 Robinhood Chain 上执行 swap、bridge、DCA 定投、价格触发与止盈止损，经 0x/Uniswap 报价，网关强制执行单笔/每日限额与价格冲击护栏，大额订单需人工审批。内核是通用代理：Pilot Router 分层路由消息，支持 20+ 模型提供商、50+ 技能与 MCP、本地 Markdown 记忆、沙箱隔离与多渠道（Telegram/Slack/CLI 等）。许可 Apache-2.0，交易走 AgentOS DEX 收取 20/5 bps 手续费。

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

- 本地加密保险库存钥，签名在本机完成，服务端不持有密钥
- 网关强制护栏：单笔 100 USD/日 1,000 USD/价格冲击 5% 等审批规则
- Pilot Router 本地小模型分类路由，支持 20+ 模型提供商与回退
- DCA、价格触发、止盈止损按计划执行，并记录成本与 PnL 账本

## 适用场景

- 在 Base 上用自然语言让代理定投与止损代币
- 跨 Base 与 Robinhood Chain 桥接资产
- 本地保管私钥进行链上交易
- 用同一代理做行情研究并定时推送报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  AgentOS — The AI agent that trades for you. Your machine, your keys.
> L24: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L100: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-11-29"]
    y-axis "stars" 82 --> 84
    line [83, 83]
```

2026-11-27 83 → 2026-11-29 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b89705d29511` · [字段定义](../../DATASET.md)*
