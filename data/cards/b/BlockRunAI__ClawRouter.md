# BlockRunAI/ClawRouter

⭐ 6,683 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**给自主 agent 用的本地 LLM 路由器，支持 USDC 微支付**

运行在本机的开源 LLM 智能路由器：对每个请求做 15 维本地分析（<1ms），路由到可胜任的最便宜模型，聚合 92 个聊天模型及图像、视频、语音等 API。计费两种方式：x402 协议的 USDC 钱包签名支付（面向无法注册账号的自主 agent），或传统信用卡充值生成的 API key。另含 9 个免费模型、OpenClaw 插件、Electron 桌面控制面板，以及面向 continue.dev/Cursor/OpenAI SDK 的本地代理（端口 8402）。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 15 维评分路由，<1ms 选出最便宜的胜任模型
- x402 协议 USDC 钱包签名即认证，agent 无需账号与 API key
- 9 个免费模型开箱即用，无需注册与密钥
- 提供 OpenClaw 插件、npm CLI 与 macOS 桌面控制面板

## 适用场景

- 让自主 agent 用钱包签名自行支付模型调用费用
- 在 continue.dev/Cursor 中通过本地代理按成本自动路由模型
- 以一个端点和一个余额访问 92 个聊天模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The LLM router built for autonomous agents
> L28: > **ClawRouter** is an open-source smart LLM router: on its `auto` profile it costs 84 % less than pinning Claude O
> L169: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 6672 --> 6684
    line [6676, 6677, 6678, 6677, 6676, 6675, 6674, 6675, 6674, 6673, 6674, 6675, 6674, 6676, 6675, 6676, 6677, 6678, 6682, 6683]
```

2026-12-03 6,676 → 2027-01-01 6,683（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8e007395ef98` · [字段定义](../../DATASET.md)*
