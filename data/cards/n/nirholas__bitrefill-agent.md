# nirholas/bitrefill-agent

⭐ 16 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/nirholas/bitrefill-agent) · [官网](https://github.com/nirholas/bitrefill-agent#readme) · 个人维护

**指导用户用加密货币购买礼品卡/eSIM/话费充值的 AI 购物助手 agent**

一个 SperaxOS agent 定义，同时打包为 Claude Code 插件技能：通过系统提示词教会 AI 模型 Bitrefill 的购买流程——搜索 170+ 国家的礼品卡、eSIM 与话费充值，获取面额、创建发票、加密货币支付并取回兑换码。本仓库不含 API 调用实现，实际请求由 sperax-bitrefill 插件提供；支持 Personal/Business/Affiliate 三种 API 层级。技能要求在创建或支付发票前向用户展示明细并等待明确确认，且不得在聊天中收取密钥或助记词。安装需 Bun 做 校验与构建，License 为 All rights reserved。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖搜索→面额→发票→支付→兑换码的完整购买流程
- 支持账户余额、Bitcoin、Lightning、Ethereum、USDC/USDT 等支付方式并提示退款限制
- 18 个 locale 翻译文件
- 提供 Bitrefill 测试商品以无真实资金试运行

## 适用场景

- 让 AI 助手引导完成加密货币购买礼品卡或 eSIM
- 为 Bitrefill Personal/Business/Affiliate API 接入提供 agent 定义
- BRGC 批量礼品卡与联盟佣金追踪场景

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Bitrefill Shopping Assistant Agent is a SperaxOS agent definition (and a Claude Code plugin skill) that guides users
> L46: A SperaxOS agent whose system prompt teaches an AI model the Bitrefill purchase flow: product search, denominations

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/bitrefill-agent 星数(近 2 点)"
    x-axis ["2026-10-26", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-10-26 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b10a008263ac` · [字段定义](../../DATASET.md)*
