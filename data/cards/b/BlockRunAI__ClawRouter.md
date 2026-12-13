# BlockRunAI/ClawRouter

⭐ 6,675 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 Agent 的本地 LLM 路由器，支持加密货币微支付**

开源的智能 LLM 路由器，在本地按 15 个维度分析请求，<1ms 内路由到可胜任的最便宜模型；聚合 90 个聊天模型及图像、视频、语音、实时数据 API。支付方式有三条路径：本地生成钱包以 USDC 按 x402 协议逐请求结算（Solana/Base/Arc）、信用卡注册换取 API key、或使用 9 个免注册免费模型。以 npm 包形式分发，可作为 OpenClaw 插件安装，也提供独立本地代理（端口 8402）与 macOS Electron 控制台，兼容 OpenAI 协议客户端。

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

- 本地 <1ms 的 15 维智能路由，自动选择最便宜可胜任模型
- 钱包签名即认证：x402 + USDC 逐请求微支付，无需账号注册
- 9 个免费模型开箱可用，另支持信用卡 API key 路径
- MIT 许可，可作为 OpenClaw 插件或独立 OpenAI 兼容代理运行

## 适用场景

- 让自主 Agent 自行为模型调用付费而无需人工注册账号
- 为 OpenClaw/Cursor/continue.dev 等客户端配置统一的模型入口
- 在成本敏感场景下按请求自动路由到最便宜的可胜任模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: > **ClawRouter** is an open-source smart LLM router: on its `auto` profile it costs 84 % less than pinning Claude O
> L169: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed
> L182: - **No model selection** — 15 -dimension scoring + constraint-first ranking (router-core) picks the right model au

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 23 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 6663 --> 6679
    line [6665, 6664, 6665, 6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677, 6678, 6677, 6676, 6675, 6674, 6675, 6675]
```

2026-11-14 6,665 → 2026-12-13 6,675（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `44dde3622044` · [字段定义](../../DATASET.md)*
