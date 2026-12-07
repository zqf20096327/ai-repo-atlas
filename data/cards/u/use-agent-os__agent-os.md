# use-agent-os/agent-os

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地运行的 AI 交易代理：聊天下单做 DCA 与止损**

开源、local-first 的 AI 交易代理：代理持有本机加密金库中的 EVM 钱包，通过 AgentOS DEX 在 Base 与 Robinhood Chain 上执行 swap、bridge、DCA 定投、价格触发与止盈止损。密钥不出本机，签名在本地完成；网关侧设置每单 100 USD 审批阈值、每钱包每日 1,000 USD 上限与 5% 价格冲击护栏，大额订单需人工审批。同一代理可做代币研究、定时报告，支持 20+ 模型供应商、50+ 技能与 MCP。提供 macOS dmg、Windows 便携包、uv 安装与源码路径。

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

- 密钥存于本机加密金库，签名本地完成，服务端不持钥
- 网关强制执行护栏：每单审批阈值、每日上限、价格冲击限制
- Pilot Router 按消息分类选择四档模型，默认本地小模型离线运行
- 可作 stdio MCP server，被其他 MCP 客户端调用

## 适用场景

- 在 Base / Robinhood Chain 上用聊天指令执行 swap 与跨链
- 设置每周定投与跌破 10% 自动减仓等定时策略
- 让代理研究代币并定时推送报告到 Telegram/Slack/Discord

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5:  Local-first agentic trading.
> L95: Trading runs on a general-purpose agent, so the same assistant can research
> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "use-agent-os/agent-os 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-07"]
    y-axis "stars" 80 --> 84
    line [83, 81, 81]
```

2026-11-27 83 → 2026-12-07 81（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3c835dad5c3b` · [字段定义](../../DATASET.md)*
