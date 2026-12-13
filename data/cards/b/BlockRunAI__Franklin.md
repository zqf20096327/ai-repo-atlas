# BlockRunAI/Franklin

⭐ 573 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**带 USDC 钱包的终端 AI agent，按成果付费执行交易与研究任务**

TypeScript 编写的 CLI 形态自主经济 agent，以 npm 包分发，也提供桌面端、VS Code 扩展及 Telegram/Slack 远程接入。它持有用户可控的 USDC 钱包，通过 x402 微支付协议逐笔结算模型调用、行情数据、搜索与媒体生成费用；另可用 BlockRun 预付 API key 支付。核心机制：94 个模型中按任务选型、交易指令须经用户批准的交易计划、对抗性审查的自主目标执行、钱包绑定的交易日志与记忆，以及多 agent 并发的浏览器控制面板。默认可用免费模型起步，无需钱包与 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- x402 微支付逐笔结算，钱包即身份，无订阅与速率限制
- 真实资金交易硬门禁：交易计划须用户批准，预算 15 分钟过期
- 自主目标执行带对抗性审查与支出上限（--max-spend）
- 钱包绑定交易日志与多 agent 并发控制面板

## 适用场景

- 给 agent 设预算和目标，让它自主完成交易信号分析与研报
- 通过 Telegram/Slack 在手机上监控并批准 agent 的交易计划
- 免订阅按次付费调用多模型与图片/视频/音乐生成

## 场景标签

`金融量化` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L191: Franklin is **chat-first**. You do not wire a DAG, configure six API keys, or commit to one model vendor. You stat

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 12 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13"]
    y-axis "stars" 563 --> 574
    line [564, 565, 566, 567, 568, 569, 570, 569, 570, 572, 573, 573]
```

2026-11-14 564 → 2026-12-13 573（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ad74bcbf4232` · [字段定义](../../DATASET.md)*
