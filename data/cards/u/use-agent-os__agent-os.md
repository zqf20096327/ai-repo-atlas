# use-agent-os/agent-os

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地运行的 AI 交易 agent：聊天下单、DCA、止损**

开源、local-first 的加密货币交易 agent：持有本机加密钱包，在 Base 与 Robinhood Chain 上执行 swap、bridge、DCA 定投与价格触发止损，密钥存于本地加密 vault，签名不离开机器。网关层强制执行订单护栏（单笔 100 USD 阈值、每日 1,000 USD 上限、5% 价格冲击需人工审批）。交易运行在通用 agent 之上，附带 Pilot Router 按消息分级选模型、50+ 技能与 MCP 工具、本地记忆与多渠道界面（桌面 App/Web/CLI/Telegram 等）。提供 macOS dmg、Windows 便携包、uv 安装与源码构建。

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

- 密钥存本地加密 vault，DEX 返回未签名 calldata，签名在本机完成
- 网关强制护栏：单笔阈值、每日上限、价格冲击与 bridge 均需审批
- Pilot Router 分四级选模型，默认小模型本机离线运行
- 20+ LLM provider 可切换并支持 fallback，可作 stdio MCP server

## 适用场景

- 在 Base/Robinhood Chain 上通过聊天执行 swap、bridge 与 DCA 定投
- 设置价格触发与止盈止损后按计划自动执行
- 用本机密钥管理链上交易而不用托管服务
- 作为 MCP server 供其他本地客户端调用交易工作流

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L25: AgentOS is an open-source AI agent that holds its own EVM wallets and
> L38: - **DCA mandates, price triggers, and take-profit/stop-loss brackets** that run on a schedule, without you watching
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 80 --> 88
    line [83, 81, 82, 84, 85, 86, 87, 86, 86]
```

2026-11-27 83 → 2026-12-26 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `35b948d02686` · [字段定义](../../DATASET.md)*
