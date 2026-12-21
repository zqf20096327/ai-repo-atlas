# use-agent-os/agent-os

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地运行、私钥不离机的 AI 加密交易 agent**

开源的本地优先 agentic 交易系统：agent 持有自己的 EVM 钱包，在 Base 与 Robinhood Chain 上执行 swap、bridge、DCA 定投、止盈/止损挂单与 Uniswap V4 流动性管理，密钥存于本机加密 vault，签名在本地完成。网关层强制执行护栏（单笔 100 USD 需批准、每日 1,000 USD 上限、5% 价格冲击阈值），大额订单等待用户批准。交易之外还提供通用 agent 能力：Pilot Router 分层路由、20+ LLM provider 接入、50+ 技能与 MCP、本地记忆与沙箱。提供 macOS dmg、Windows 便携包、uv 安装与源码构建。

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

- 本地加密 vault 存密钥，签名在本机完成，服务端不持钥不广播
- 网关强制护栏：单笔/每日限额与价格冲击阈值，提示词无法绕过
- 20+ LLM provider 接入并可切换，默认 OpenRouter，含本地模型路由
- 可作为 stdio MCP server 供其他 MCP 客户端调用

## 适用场景

- 在 Base/Robinhood Chain 上自动化定投与止盈止损
- 用自然语言让 agent 执行链上 swap 与跨链
- 本机管理钱包私钥并限定交易额度

## 场景标签

`金融量化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop
> L105: |**Every surface**|The AgentOS App, Web UI, CLI, Telegram, Slack, Discord, and Email share one gateway and one tur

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b85e72b724cd` · [字段定义](../../DATASET.md)*
