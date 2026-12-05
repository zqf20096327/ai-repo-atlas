# BlockRunAI/Franklin

⭐ 570 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**自带 USDC 钱包的自主经济 agent：按结果付费执行交易与研究任务**

Franklin 是 BlockRun 团队发布的 TypeScript 自主经济 agent，以 npm 包和终端 CLI 形式运行：持有用户掌控的 USDC 钱包，通过 x402 微支付协议按次结算，购买模型调用、行情数据、搜索与媒体生成，旗舰场景为交易——购买实时行情、生成交易计划待用户批准后才执行资金操作，并维护钱包绑定的交易日志与跨会话目标。支持 Solana/Base/Arc 三条链或预付费 API key 两种付费路由，提供 VS Code 扩展与 macOS/Windows 桌面 beta，需 Node.js 20.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 钱包即身份：USDC on-chain 按次结算，无需注册或 KYC
- 交易计划需用户批准后资金才移动，钱包余额为硬性预算上限
- 从 93 个模型中按任务选型，支持 Solana/Base/Arc 三链与预付费 key 双路由
- x402 微支付协议逐笔记录实际结算金额，提供 franklin stats/balance 支出追踪

## 适用场景

- 让我设定预算与目标，由 agent 自主购买数据与模型完成交易研究
- 不想订阅 AI 服务，只为实际完成的任务按结果付费
- 在终端和 VS Code 之间共享同一钱包与配置管理 agent 任务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L34: Funding it is your choice. Fund a **USDC wallet** and every paid action routes through the x402 micropayment protoc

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d956bb3c1d8a` · [字段定义](../../DATASET.md)*
