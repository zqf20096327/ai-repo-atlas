# BlockRunAI/ClawRouter

⭐ 6,675 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 Agent 的本地 LLM 路由器：钱包签名即账户**

开源（MIT）的本地 LLM 智能路由器：每条请求在本地按 15 个维度打分并路由到可胜任的最便宜模型，路由耗时低于 1ms。面向无法注册账号、只能签名的自主 Agent，支持钱包生成与 x402 USDC 微支付（Solana/Base），也支持信用卡注册获取 API key，另有 9 个免费模型无需任何注册。提供 OpenClaw 插件、npm 全局 CLI、端口 8402 的本地代理（兼容 OpenAI 协议客户端）及 macOS Electron 桌面控制台，聚合 93 个聊天模型及图像、视频、语音等 API。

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

- 本地 15 维度打分路由，<1ms 选出可胜任的最便宜模型
- x402 协议 USDC 微支付，钱包签名即认证，无账号/密钥
- 9 个免费模型开箱即用，无需注册、密钥或钱包
- 聚合 93 个聊天模型及图像/视频/语音/实时数据 API

## 适用场景

- 让自主 Agent 自行为每次 LLM 调用付费，无需人工注册
- 用本地代理为 continue.dev/Cursor 等客户端统一接入多模型
- 按请求成本自动在多家模型间路由以降低开支

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The LLM router built for autonomous agents
> L28: > **ClawRouter** is an open-source smart LLM router: on its `auto` profile it costs 84 % less than pinning Claude O
> L169: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6663 --> 6679
    line [6665, 6664, 6665, 6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677, 6678, 6677, 6676, 6675, 6674, 6675]
```

2026-11-13 6,665 → 2026-12-12 6,675（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `0273f8d3bdf9` · [字段定义](../../DATASET.md)*
