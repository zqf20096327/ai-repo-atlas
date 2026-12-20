# BlockRunAI/ClawRouter

⭐ 6,674 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 agent 的本地 LLM 路由器，支持钱包签名与 USDC 微支付**

开源（MIT）智能 LLM 路由器，以 OpenClaw 插件或本地代理（端口 8402）形式运行，对本机每个请求做 15 维分析并路由到 89 个模型中的可用选项，声称路由耗时低于 1ms。面向无法注册账户的自主 agent：钱包签名即账户，x402 协议下的 USDC 逐请求结算；也支持信用卡充值生成的 API key。提供 9 个免费模型、Electron 桌面控制面板（macOS），以及与 continue.dev、Cursor 等 OpenAI 兼容客户端的接入示例。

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

- 本地路由：<1ms 完成 15 维评分与约束优先排序
- 双支付路径：x402 USDC 钱包签名或信用卡充值 API key
- 9 个免费模型，无需注册、无需 key、无需钱包
- 一个端点覆盖 89 个聊天模型及图像/视频/语音/数据 API

## 适用场景

- 让自主 agent 无账户地自行付费调用 LLM
- 在本地代理上按请求自动选择最便宜的可用模型
- 为 continue.dev/Cursor 等客户端接入多模型统一端点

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
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 6665 --> 6679
    line [6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677, 6678, 6677, 6676, 6675, 6674, 6675, 6674, 6673, 6674, 6675, 6674, 6674]
```

2026-11-21 6,666 → 2026-12-20 6,674（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `7d373e8b305e` · [字段定义](../../DATASET.md)*
