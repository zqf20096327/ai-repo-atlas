# use-agent-os/agent-os

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/use-agent-os/agent-os) · [官网](https://useagentos.dev) · 组织维护

**本地优先的开源交易 Agent：链上兑换、跨链、定投与止损**

运行在本机的通用 AI Agent，持有本地加密保险库中的 EVM 钱包，通过 AgentOS DEX 在 Base 与 Robinhood Chain 执行兑换、跨链、定投指令与止盈止损挂单；同时支持 Uniswap V4 流动性管理与逐钱包成本/盈亏台账。密钥不出本机，网关强制执行订单护栏（单笔 100 美元、每日 1,000 美元上限等），大额订单需人工审批。提供 macOS dmg、Windows 便携包、uv 安装与源码构建，Apache-2.0 许可，模型 API key 由用户自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地加密保险库保存密钥，签名在本机完成，服务端不持钥
- 网关强制护栏：单笔/日限额、价格影响阈值、人工审批队列
- 20+ LLM 提供方接入（默认 OpenRouter，含 Ollama 本地模型）并带 Pilot Router 分层路由
- 可作 stdio MCP server，被其他 MCP 客户端调用，并提供 OpenClaw/Hermes 迁移命令

## 适用场景

- 在本机保管私钥的前提下进行链上兑换与跨链
- 为代币设置每周定投与价格触发止损
- 把链上交易能力通过 MCP 桥接给自己的本地客户端
- 用同一助手做代币研究并定时把报告发到 Telegram/Slack/Discord

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L101: |**20+ LLM providers**|OpenRouter (default), the Bankr LLM Gateway, OpenCAP, Surplus Intelligence, OpenAI, Anthrop
> L102: |**50+ skills and MCP**|Coding, GitHub, deep research, market data, office files, and more, loaded only when a tas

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ee6cdaa59553` · [字段定义](../../DATASET.md)*
