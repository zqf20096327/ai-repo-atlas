# BlockRunAI/Franklin

⭐ 564 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**自带 USDC 钱包的终端 AI agent：按结果付费执行交易与研究任务**

Franklin 是 BlockRun 团队发布的自主经济 agent，以 npm 包形式提供终端界面。核心机制：绑定 USDC 钱包或充值预付 API key 后，通过 x402 微支付协议按次结算模型调用与付费工具（搜索、行情、图像/视频/音乐生成），从 92 个模型中按任务选型；真实资金交易（Jupiter、0x、Polymarket）被硬性门控在用户审批的交易计划之后，预算按笔扣减并 15 分钟过期。需 Node.js 20.19+。免费档默认使用无需钱包与 key 的免费模型。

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

- x402 微支付按次结算，钱包即身份，无需注册账户
- 交易计划硬门控：未经用户审批不执行真实资金交易，含 --trust 模式
- 从 92 个模型按任务选型，聊天按 provider 成本零加价计费
- 对抗性验证机制审计自主目标的完成证据

## 适用场景

- 设置预算让 agent 自主完成交易信号与研究任务
- 按结果付费调用付费 API 与媒体生成，不买订阅
- 多 agent 并行监控不同策略并集中审批交易计划
- 通过 Telegram/Slack 远程驱动同一钱包的 agent

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 562 --> 574
    line [570, 569, 570, 572, 573, 563, 564, 564]
```

2026-12-03 570 → 2027-01-02 564（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bc6293a82913` · [字段定义](../../DATASET.md)*
