# BlockRunAI/ClawRouter

⭐ 6,674 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**给自主 agent 用的本地 LLM 路由器：一个钱包调用 93 个模型**

开源 LLM 路由器，运行在本机、本地 <1ms 内按 15 维评分将请求路由到能完成该任务的最低价模型。面向无法注册账号或填信用卡的自主 agent：以钱包签名为身份、x402 协议的 USDC 按请求结算（Solana/Base），也支持信用卡充值后用 API key。提供 9 个免费模型、无需注册即可使用。接入方式包括 OpenClaw 插件、独立本地代理（端口 8402，兼容 OpenAI SDK/continue.dev/Cursor）及 macOS Electron 桌面控制面板。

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

- 本地路由：15 维评分 + 约束优先排序，<1ms 选择模型
- agent 原生支付：钱包签名即认证，USDC 经 x402 按请求结算
- 9 个免费模型，无注册、无 key、无钱包
- OpenClaw 插件一键安装，另有 macOS Electron 桌面控制面板

## 适用场景

- 让自主 agent 自行支付并调用多家模型
- 在 continue.dev/Cursor 等客户端通过本地代理使用 93 个模型
- 按请求成本自动选择最低价可用模型以降低开销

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
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 6661 --> 6679
    line [6662, 6663, 6665, 6664, 6665, 6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677, 6678, 6677, 6676, 6675, 6674]
```

2026-11-11 6,662 → 2026-12-10 6,674（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `9421341a8cd8` · [字段定义](../../DATASET.md)*
