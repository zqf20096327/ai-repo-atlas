# BlockRunAI/ClawRouter

⭐ 6,675 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/BlockRunAI/ClawRouter) · [官网](https://www.npmjs.com/package/@blockrun/clawrouter) · 组织维护

**面向自主 Agent 的本地 LLM 路由器：钱包签名即账号、x402 USDC 计费**

开源 LLM 智能路由器，本地运行、路由耗时低于 1ms：对每条请求按 15 个维度评分，路由到能完成该任务的最便宜模型；聚合 OpenAI、Anthropic、Google、xAI、DeepSeek 等 93 个聊天模型，另有图像、视频、语音与数据类 API。区别于面向人类开发者的路由器，其默认路径以本地生成的钱包签名为认证，按请求以 USDC（Solana/Base 上的 x402 协议）结算；也支持信用卡充值后使用 API key。9 个模型免注册免密钥免费可用。安装方式为 npm 全局安装或 npx 运行，可作为 OpenClaw 插件或独立本地代理（端口 8402）接入 OpenAI 兼容客户端；另有 macOS Electron 桌面控制面板。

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

- 15 维度本地评分路由，<1ms 选出最便宜的可用模型
- 钱包签名即账号，USDC 按请求结算（x402），或信用卡 API key
- 93 个聊天模型聚合于一个端点和一个余额，9 个模型免费免注册
- OpenClaw 插件安装、npx 独立代理（端口 8402）、macOS Electron 控制面板三种形态

## 适用场景

- 让自主 Agent 无需注册账号即可自行支付并调用多个 LLM
- 在 continue.dev/Cursor/OpenAI SDK 等客户端通过本地代理使用智能路由
- 以免费模型零成本试用后再决定是否充值付费模型
- macOS 上用桌面面板一键管理多个 Agent 的接入配置与钱包余额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: > **ClawRouter** is an open-source smart LLM router: on its `auto` profile it costs 84 % less than pinning Claude O
> L169: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed
> L169: **ClawRouter is how an agent reaches it.** BlockRun is the gateway and the billing; ClawRouter is the MIT-licensed

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/ClawRouter 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6654 --> 6680
    line [6656, 6662, 6663, 6665, 6664, 6665, 6664, 6665, 6666, 6667, 6669, 6670, 6669, 6671, 6670, 6668, 6672, 6676, 6677, 6678, 6677, 6676, 6676]
```

2026-11-08 6,656 → 2026-12-08 6,676（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `91d864bf2c98` · [字段定义](../../DATASET.md)*
