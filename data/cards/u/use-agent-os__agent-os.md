# use-agent-os/agent-os

⭐ 89 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**给加密货币交易者的本地优先链上交易 AI agent**

开源、本地优先的链上交易 agent：持有本地加密保管库中的 EVM 钱包，经 AgentOS DEX 执行 swap、bridge、DCA 定投、止盈止损与 Uniswap V4 流动性操作，覆盖 Base、Robinhood Chain 与 Arbitrum One。密钥密码加密存于本机，签名本地完成，服务端不持钥不广播；网关层强制单笔、日上限与价格冲击护栏，超限订单需人工批准。交易之外也是通用 agent：20+ 模型提供方、50+ 技能与 MCP、本地记忆、沙箱、多渠道界面，可作 stdio MCP 服务器供其他客户端调用。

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

- 本地加密保管库存钥，签名在本机完成，服务端不持钥不广播
- 网关强制执行单笔阈值、日上限与价格冲击护栏
- 20+ LLM 提供方可切换，Pilot Router 按消息选择模型层级
- 可作 stdio MCP 服务器，供其他本地 MCP 客户端调用会话流程

## 适用场景

- 让 agent 在 Base/Robinhood Chain 上代为执行 swap、bridge 与转账
- 设置定时 DCA 定投与价格触发的止盈止损
- 用聊天或桌面 Trading Desk 下单，同时跟踪成本与盈亏
- 从其他 MCP 客户端接入 AgentOS 会话工作流

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L89: your own model provider key. The on-device Pilot Router sends each message
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 80 --> 90
    line [81, 82, 84, 85, 86, 87, 86, 87, 88, 89, 89]
```

2026-12-04 81 → 2027-01-02 89（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0bf6136dde8f` · [字段定义](../../DATASET.md)*
