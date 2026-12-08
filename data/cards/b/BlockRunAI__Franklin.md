# BlockRunAI/Franklin

⭐ 573 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**自带 USDC 钱包的终端 AI 代理：按结果付费执行交易与研究**

Franklin 是一个持 USDC 钱包的自主经济代理终端：用户给出目标与预算，代理自行调用付费 API 购买行情数据、生成交易计划、执行研究任务，交易须用户批准后才执行。付费走 x402 链上微支付（Solana/Base/Arc）或 BlockRun 预付 API key 两条路线，默认可用免费模型无需钱包。经 npm 分发，支持 Telegram/Slack 远程控制与浏览器多代理面板，交易日志与记忆绑定钱包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- x402 链上微支付或预付 API key 两种付费路线
- 真实资金交易须通过用户批准的交易计划，预算按笔扣减、15 分钟过期
- 自主目标带对抗性审查者验证与 --max-spend 上限
- 支持 93 个模型按任务选择，含图像/视频/音乐生成工具

## 适用场景

- 设定预算让代理自动完成加密市场研究与交易信号分析
- 通过 Telegram/Slack 在手机上远程指挥代理执行任务
- 用浏览器面板同时管理多个代理并批准其交易计划

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L206: Real-money trades (Jupiter, 0x, Polymarket) are hard-gated behind a **trade plan**: the agent proposes a structure

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 562 --> 574
    line [563, 564, 565, 566, 567, 568, 569, 570, 569, 570, 572, 573, 573]
```

2026-11-08 563 → 2026-12-08 573（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8e25d0ed8d45` · [字段定义](../../DATASET.md)*
