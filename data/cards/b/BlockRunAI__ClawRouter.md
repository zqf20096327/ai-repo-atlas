# BlockRunAI/ClawRouter

⭐ 6,675 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 agent 的本地 LLM 路由器，支持钱包签名 USDC 付款**

MIT 许可的开源 LLM 路由器，运行于本地，对每个请求做 15 维分析并在 1ms 内路由到 91 个聊天模型中成本最低的可用模型。面向无法注册账户或使用信用卡的自主 agent：钱包签名即身份，通过 x402 协议以 USDC 在 Solana/Base 上按请求结算；也支持信用卡充值后以 API key 使用。9 个模型免注册免费。提供 OpenClaw 插件、npx 本地代理（端口 8402）与 macOS Electron 桌面端三种使用方式，兼容 OpenAI 协议客户端。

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

- 本地 15 维评分路由，<1ms 决策，零外部依赖
- x402 钱包签名认证，USDC 按请求结算（Solana/Base）
- 9 个免费模型，无注册、无 key、无钱包即可使用
- 兼容 OpenAI 协议客户端（continue.dev、Cursor、OpenAI SDK）

## 适用场景

- 让自主 agent 自行为 LLM 调用付费，无需人工注册
- 通过本地智能路由降低多模型调用成本
- 为 OpenClaw 等 agent 框架接入 91 个模型统一端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The LLM router built for autonomous agents
> L28: > **ClawRouter** is an open-source smart LLM router: on its `auto` profile it costs 84 % less than pinning Claude O
> L169: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 6663 --> 6679
    line [6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677, 6678, 6677, 6676, 6675, 6674, 6675, 6674, 6673, 6674, 6674]
```

2026-11-18 6,664 → 2026-12-17 6,674（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `f825e93c96f9` · [字段定义](../../DATASET.md)*
