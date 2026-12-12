# BlockRunAI/Franklin

⭐ 573 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**自带 USDC 钱包的自主经济 agent：按结果付费执行交易与研究任务**

Franklin 是由 BlockRun 团队发布的 TypeScript 自主经济 agent，以 npm 包分发。它持有 USDC 钱包，通过 x402 微支付协议按调用在链上结算，购买模型调用、市场数据、搜索与媒体生成服务。交易作为主打场景：代理读取 CoinGecko 实时数据并在本地计算 RSI/MACD 等指标，真实交易（Jupiter、0x、Polymarket）须经用户批准的结构化交易计划才会执行。支持钱包与预付费 API key 两种支付方式，另提供桌面应用、VS Code 扩展、Telegram/Slack 远程控制与多代理面板。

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

- 钱包即身份：USDC 经 x402 协议按动作在链上结算，支持 Solana/Base/Arc 三条链
- 真实交易硬性门控于用户批准的交易计划，批准预算 15 分钟过期
- 从 94 个模型中按任务选择，免费模式下无需钱包与 API key 即可运行
- 自主目标配对抗性审查：完成声明由审查面板核验证据，受回合与支出上限约束

## 适用场景

- 设定预算让代理自主完成加密市场研究与交易信号分析
- 批准交易计划后由代理在受限预算内执行链上交易
- 通过 Telegram/Slack 在手机上远程驱动代理并批准其操作
- 为长期目标（如资金费率监控）设置定时循环任务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L36: Built by the BlockRun team. Apache-2.0. TypeScript. Ships as one npm package.

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 563 --> 574
    line [564, 565, 566, 567, 568, 569, 570, 569, 570, 572, 573, 573]
```

2026-11-13 564 → 2026-12-12 573（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `eb5d3ebacf97` · [字段定义](../../DATASET.md)*
