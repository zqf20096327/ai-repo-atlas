# CoinFello/hermes-wallet

⭐ 19 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/CoinFello/hermes-wallet) · [官网](https://coinfello.com) · 个人维护

**Hermes Agent 的 DeFi 钱包插件：对话执行链上交易**

面向 Hermes Agent 的插件，提供 22 个 `coinfello_*` 工具与 1 个 playbook 技能，覆盖 swap、bridge、LP、perps、收益等链上操作，通过 CoinFello 的 MCP 服务器与 OAuth 2.1 + PKCE 登录接入。钱包强制执行每日支出限额，逐步操作前经 Hermes 审批，审批摘要使用服务端缓存的意图内容。提供桌面面板显示组合、活动与限额设置。README 未给出测试与许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 agent 工具：读余额/持仓/订单、报价、准备与执行交易
- 钱包侧强制每日支出限额，调高需浏览器审批
- OAuth 2.1 授权码 + PKCE 登录，插件不接触令牌
- Hermes 桌面面板显示组合、活动、限额与卡片

## 适用场景

- 通过对话让 agent 代为执行 swap、bridge 等链上操作
- 为 agent 设定每日交易限额并逐步审批资金动作
- 在 Hermes 桌面端查看多链组合与交易活动
- 定时或条件触发的自动化链上策略

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: agent the only DeFi interface you need: tell it what you want and it executes
> L24: You give your agent a daily spending limit, and CoinFello checks it on every
> L127: hermes plugins install hermes-wallet

## 星数曲线

```mermaid
xychart-beta
    title "CoinFello/hermes-wallet 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 15 --> 20
    line [16, 18, 19, 19]
```

2026-12-19 16 → 2026-12-24 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b4e45a0a8b44` · [字段定义](../../DATASET.md)*
