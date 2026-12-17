# BlockRunAI/Franklin

⭐ 563 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**带 USDC 钱包的自主经济 agent：花钱调用模型与付费 API 完成任务**

以 npm 包形式发布的终端 AI agent，持有 USDC 钱包并按行动付费（x402 微支付协议，链上结算），也支持充值 prepaid 余额用 API key。核心机制：从 90 个模型中按任务选型、交易计划须用户批准后才执行（预算 15 分钟过期）、自主目标由对抗性审核员验证、钱包绑定的交易日志与记忆跨会话复用。默认可零成本使用免费模型（无需钱包与 API key）。旗舰场景为交易信号（CoinGecko 实时数据，RSI/MACD 等本地计算）。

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

- USDC 钱包 + x402 微支付：链上按行动结算，无订阅无账户
- 真实交易硬门禁：结构化 trade plan 须用户批准，含 --trust 在内所有模式
- 自主目标的对抗性验证：审核员驳斥无证据的完成声明，受 --max-spend 限制
- 多终端形态：CLI、桌面应用、VS Code 扩展、Telegram/Slack 远程控制

## 适用场景

- 设置预算让 agent 自主完成研究与交易任务
- 每次交易前审批结构化交易计划再执行
- 通过手机 Telegram/Slack 远程指挥常驻机器上的 agent
- 多策略多市场并行管理一批 agent（franklin serve + panel）

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L36: Built by the BlockRun team. Apache-2.0. TypeScript. Ships as one npm package.

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-17"]
    y-axis "stars" 562 --> 574
    line [565, 566, 567, 568, 569, 570, 569, 570, 572, 573, 563, 563]
```

2026-11-18 565 → 2026-12-17 563（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `02ac7b3f2d27` · [字段定义](../../DATASET.md)*
