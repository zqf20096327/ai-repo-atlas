# BlockRunAI/Franklin

⭐ 570 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**带 USDC 钱包的自主经济 AI agent，按结果付费执行交易与研究任务**

TypeScript 编写的终端 agent，以 npm 包发布：持有用户自控的 USDC 钱包，通过 x402 微支付协议按次结算，购买模型调用、行情数据、搜索与媒体生成；交易计划需用户批准后执行，跨会话维护目标与钱包绑定的交易日志，从 93 个模型中按任务选择。付费提供两条路径：链上钱包（Solana/Base/Arc）或 BlockRun 预付 API key，二者可同时配置。要求 Node.js 20.19+，另有 VS Code 扩展与 macOS/Windows 桌面 Beta 版。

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

- x402 链上微支付按动作结算，钱包即身份，无需注册
- 交易计划经用户批准后执行，预算上限即钱包余额
- 从 93 个模型中按任务选型，钱包与 API key 双付费路径
- 钱包模式支出精确到链上结算额，聊天支出按 token 估算并标记

## 适用场景

- 用 USDC 预算让 agent 自主执行交易与研究任务
- 按动作付费调用多个前沿模型与付费 API，无需订阅
- 在终端与 VS Code 间共用同一钱包与会话历史

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L36: Built by the BlockRun team. Apache-2.0. TypeScript. Ships as one npm package.
> L46: > **Requires Node.js 20.19+ (Node 22 LTS recommended).** Check with `node -v`. Older Node crashes at startup with `

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 562 --> 571
    line [563, 564, 565, 566, 567, 568, 569, 570, 570]
```

2026-10-29 563 → 2026-12-01 570（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4ad896bde780` · [字段定义](../../DATASET.md)*
