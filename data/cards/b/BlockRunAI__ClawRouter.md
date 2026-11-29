# BlockRunAI/ClawRouter

⭐ 6,668 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 Agent 的本地 LLM 路由器：钱包签名即账户，USDC 按请求付费**

MIT 许可的 TypeScript 开源 LLM 路由器，作为 BlockRun 平台的客户端入口：本地运行 15 维评分路由（<1ms），将请求转发到 93 个聊天模型及图像/视频/语音等接口。支付支持三种路径——USDC x402 钱包签名（Solana/Base，无需注册）、信用卡充值后的 API key、以及 8 个免费模型（无注册无 key）。以 npm 包形式分发，可作为 OpenClaw 插件安装，或以本地代理（端口 8402）方式供 OpenAI 兼容客户端接入；macOS 另提供 Electron 桌面控制面板。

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

- 本地 15 维评分路由，<1ms 选出最便宜的可用模型
- x402 USDC 钱包签名认证，无需账户与 API key
- 8 个免费模型开箱可用，支持固定模型或 auto 路由
- 提供 OpenClaw 插件、npm CLI、本地代理与 macOS 桌面端四种形态

## 适用场景

- 让自主 Agent 通过钱包按请求付费调用多家模型
- 用 continue.dev/Cursor 等客户端接入本地路由代理降低 API 开销
- 零成本体验：固定免费模型运行路由器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L33: > **ClawRouter** is an open-source smart LLM router that reduces AI API costs by up to 84 %. It analyzes each reque
> L48: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed 

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 6630 --> 6674
    line [6633, 6639, 6640, 6643, 6646, 6648, 6650, 6633, 6656, 6662, 6663, 6665, 6664, 6665, 6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668]
```

2026-10-27 6,633 → 2026-11-29 6,668（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8c36a89dbd7e` · [字段定义](../../DATASET.md)*
