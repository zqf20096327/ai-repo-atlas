# BlockRunAI/ClawRouter

⭐ 6,677 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 Agent 的本地 LLM 路由器：钱包签名即账户**

ClawRouter 是一个 MIT 许可的开源 LLM 智能路由器，运行在本机，以本地代理形式（端口 8402）向上百个聊天模型及图像、视频、语音等 API 提供统一入口。核心机制是 15 维度请求分析与约束优先排序，在 1ms 内本地选择模型；支付方式为 x402 协议下的 USDC 微支付（Solana/Base 钱包签名即身份）或传统信用卡 API key。提供 OpenClaw 插件、独立代理、macOS Electron 控制面板三种形态，8 个模型可免费无注册使用。自称在 auto 配置下成本低于固定使用单一旗舰模型。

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

- 15 维度本地评分路由，<1ms 选型，零外部依赖
- x402 + USDC 钱包签名即鉴权，Agent 可自主按请求付费
- 91 个聊天模型统一端点，另有图像、视频、语音与实时数据 API
- 兼容 continue.dev、Cursor、VS Code 等任何 OpenAI 兼容客户端

## 适用场景

- 让自主 Agent 无需注册账号即可按调用付费使用多家模型
- 用本地智能路由降低多模型调用的总体成本
- 在编码工具中通过一个本地代理端点切换多家模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: > **ClawRouter** is an open-source smart LLM router: on its `auto` profile it costs 84 % less than pinning Claude O
> L169: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed
> L186: This is the stack that lets agents operate autonomously: **x402 + USDC + local routing**.

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 22 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 6629 --> 6682
    line [6633, 6656, 6662, 6663, 6665, 6664, 6665, 6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677, 6678, 6677]
```

2026-11-06 6,633 → 2026-12-06 6,677（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `7f154da50186` · [字段定义](../../DATASET.md)*
