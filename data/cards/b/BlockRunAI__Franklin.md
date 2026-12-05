# BlockRunAI/Franklin

⭐ 570 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**带 USDC 钱包的自主经济 Agent，按成果付费执行交易与研究**

Franklin Agent 是 BlockRun 团队以 TypeScript 发布的 npm 包（Apache-2.0），定位为持有 USDC 钱包的自主经济 Agent：购买实时行情数据、生成需人工批准的交易计划、跨会话执行带预算的长期目标，并按任务从 93 个模型中选型。付款走 x402 微支付协议（Solana/Base/Arc 链上结算）或预充值 API key 两种途径；默认可用无需钱包和 key 的免费模型。交易由 trade plan 硬性门控，批准的预算 15 分钟过期。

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

- USDC 钱包或预充值两种付款途径，经 x402 协议按动作结算
- 交易计划需人工批准，含场所/规模/止损条件等结构化字段
- 自主目标带对抗性审核（adversarial reviewers）与支出上限
- 钱包键控的交易日志与记忆跨会话可召回

## 适用场景

- 让 Agent 用真实预算执行交易信号与行情研究
- 按成果付费调用多家模型与图像/视频/音乐生成
- 通过 Telegram 或 Slack 远程驱动常驻 Agent

## 场景标签

`金融量化` `AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L36: Built by the BlockRun team. Apache-2.0. TypeScript. Ships as one npm package.
> L50: npm install -g @blockrun/franklin

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 562 --> 571
    line [563, 564, 565, 566, 567, 568, 569, 570, 569, 570]
```

2026-11-02 563 → 2026-12-05 570（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `735763d559fb` · [字段定义](../../DATASET.md)*
