# swapperfinance/swapper-toolkit

⭐ 852 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/swapperfinance/swapper-toolkit) · [官网](https://swapper.finance) · 组织维护

**为 AI agent 提供加密资金入金技能的 DeFi 工具包**

一套面向 AI agent 与编码助手的开源技能（skills）工具包：核心能力是生成 Swapper 入金链接，经用户确认后向任意钱包或交易账户充值，支持法币入金（卡支付 170+ 国家）、跨链桥（Chainlink CCIP）与加密转账，覆盖 Ethereum、Base、Solana、Bitcoin 等 60+ 链。兼容支持开放 skills 标准的 agent 框架。每个交易需用户明确批准，私钥不被存储。Token Swap 与钱包管理技能标注为 Coming Soon。另提供 TypeScript SDK 用于在应用中嵌入入金组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /swapper-deposit 技能：法币入金、加密转账、跨链桥接与账户充值
- 支持 Ethereum、Base、Arbitrum、Solana、Bitcoin、Tron 等多链，Bitcoin/Tron 可作支付来源
- 安全机制：交易需用户批准、费用透明、私钥不被存储或访问
- 提供 @swapper-finance/deposit-sdk 供开发者嵌入入金流程

## 适用场景

- agent 执行交易前检测到钱包余额不足，自动生成入金链接补足资金
- 用户想用信用卡法币入金并转入 DeFi 钱包
- 在自建应用中嵌入支持多种支付方式的入金组件

## 场景标签

 · 领域:区块链/DeFi 基础设施

## 证据(README 行号)

> L5: ## Now for your AI agent
> L7: Before an agent can trade, place a bet, or open a position, its account needs funds. This toolkit gives your agent a
> L9: Works with Claude Code, Cursor, Windsurf, OpenClaw, GitHub Copilot, CrewAI, AutoGPT, and any AI agent framework that

## 星数曲线

```mermaid
xychart-beta
    title "swapperfinance/swapper-toolkit 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-21"]
    y-axis "stars" 849 --> 855
    line [854, 853, 852, 850, 852, 853, 852, 852]
```

2026-11-22 854 → 2026-12-21 852（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a7aa09a4fc4b` · [字段定义](../../DATASET.md)*
