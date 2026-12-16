# BlockRunAI/Franklin

⭐ 563 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/BlockRunAI/Franklin) · [官网](https://franklin.run) · 组织维护

**持有 USDC 钱包的自主经济 agent：按结果付费执行交易与研究任务**

以 npm 包分发的终端 AI agent，内置 USDC 钱包（Solana/Base/Arc 三链，经 x402 协议逐笔链上结算）或预充值 API key 两种付费路径。功能包括实时市场数据指标计算、经用户审批后才执行的交易计划、跨会话的长期目标执行与对抗式验证、钱包绑定的交易日志，以及图像/视频/音乐生成等付费工具调用。默认使用免费模型，无需钱包和 API key 即可启动；付费后可调用 94 个模型。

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

- 钱包即身份：x402 微支付逐笔 USDC 结算，无需注册账号
- 真金白银交易硬门控于结构化交易计划，须用户审批且预算 15 分钟过期
- 按结果付费（YOPO）：chat 按供应商成本无加价计费，无订阅与速率限制
- 对抗式验证者小组审计自主目标的完成证据，受回合上限与 --max-spend 约束

## 适用场景

- 设定预算让 agent 自主完成加密市场研究与交易信号分析
- 通过钱包为每次模型调用与付费 API（搜索、生成、行情数据）按量付款
- 用 Telegram/Slack 在手机上远程控制并审批 agent 的交易计划

## 场景标签

`金融量化` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L32: Franklin Agent is an **autonomous economic agent** — an AI that holds a USDC wallet and spends it to get real work 
> L46: > **Requires Node.js 20.19+ (Node 22 LTS recommended).** Check with `node -v`. Older Node crashes at startup with `
> L71: Once you fund it, either way, Franklin gets more purchasing power: Opus, Sonnet, GPT, Gemini, Grok, and paid tools 

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/Franklin 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-16"]
    y-axis "stars" 562 --> 574
    line [565, 566, 567, 568, 569, 570, 569, 570, 572, 573, 563]
```

2026-11-17 565 → 2026-12-16 563（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `6b1f3e6af0ee` · [字段定义](../../DATASET.md)*
