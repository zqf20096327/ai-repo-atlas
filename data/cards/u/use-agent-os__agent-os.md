# use-agent-os/agent-os

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的加密货币交易 AI agent：链上兑换、跨桥、DCA 与止损**

开源、本地优先的交易 agent：持有本地加密保险库中的 EVM 钱包，通过 AgentOS DEX 在 Base 与 Robinhood Chain 上执行兑换、跨链桥、DCA 计划、价格触发与止盈止损，签名在本地完成，服务端不持有密钥。网关按订单阈值、日上限与价格冲击强制护栏，大额订单需人工批准。同时是通用 agent：内置 Pilot Router 分层选模型、20+ LLM 提供商、50+ 技能与 MCP、本地记忆、沙箱与多渠道接入。提供 macOS/Windows 安装包、uv 安装与源码构建。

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

- 本地加密保险库存放密钥，签名在本地完成
- 网关强制护栏：订单阈值、日上限、价格冲击需审批
- Pilot Router 本地小模型分层路由，支持 20+ LLM 提供商
- MCP server 桥接，可供其他 MCP 客户端调用

## 适用场景

- 在 Base 上按自然语言指令执行链上兑换与跨链桥
- 设置定投与止盈止损计划后无人值守执行
- 将私钥留在本机、通过护栏限制下单金额的交易自动化
- 作为 MCP server 接入其他本地客户端复用会话流程

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop
> L135: |AgentOS for Mac|macOS users|macOS 13 or newer|

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 80 --> 89
    line [83, 81, 82, 84, 85, 86, 87, 86, 87, 88]
```

2026-12-02 83 → 2026-12-31 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1c7d021e0ca9` · [字段定义](../../DATASET.md)*
