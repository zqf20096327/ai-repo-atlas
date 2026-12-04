# BlockRunAI/ClawRouter

⭐ 6,677 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 agent 的本地 LLM 路由器：钱包签名即账户，USDC 按请求付费**

MIT 许可的 TypeScript 本地路由器，为无法注册账号、无法使用信用卡的自主 agent 提供 LLM 接入：本地生成钱包，通过 x402 协议以 USDC（Solana/Base）按请求结算，也支持信用卡注册充值换取 API key。声称对每个请求做 15 维本地评分（<1ms），路由到能胜任的最便宜模型，聚合 91 个聊天模型及图像/视频/语音等工具与数据源。8 个开放权重模型免费、无需注册。作为 OpenClaw 插件或端口 8402 的本地 OpenAI 兼容代理运行，桌面端提供 Electron 控制面板。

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

- 本地 15 维评分路由，<1ms 选模型，聚合 91 个聊天模型
- x402 + USDC 按请求结算，钱包签名即认证，无需注册账号
- 8 个免费模型开箱即用，无需 key 与钱包
- 支持 OpenClaw 插件、本地代理接入 continue.dev/Cursor/任意 OpenAI 兼容客户端

## 适用场景

- 让自主 agent 自行付费调用 LLM 而无需人工注册账号
- 为编码助手配置统一的模型路由与计费端点
- 以本地路由策略降低多模型调用的 API 开销

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L33: > **ClawRouter** is an open-source smart LLM router that reduces AI API costs by up to 84 %. It analyzes each reque
> L48: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed 

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 6629 --> 6681
    line [6648, 6650, 6633, 6656, 6662, 6663, 6665, 6664, 6665, 6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677]
```

2026-11-01 6,648 → 2026-12-04 6,677（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `fdced06e0af1` · [字段定义](../../DATASET.md)*
