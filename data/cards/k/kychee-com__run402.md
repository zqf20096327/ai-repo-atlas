# kychee-com/run402

⭐ 25 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kychee-com/run402) · [官网](https://run402.com) · 组织维护

**供 AI agent 编程调用的后端基础设施：数据库、认证、存储与部署**

面向 AI agent 与编码 agent 的开源 backend-as-a-service：agent 通过 CLI、类型化 SDK 或 MCP 自主开通 Postgres 数据库、用户认证、文件存储、静态站点托管与 serverless 函数，经统一的分阶段部署流程交付，并以 x402（Base 上的 USDC）、MPP（Tempo pathUSD 或比特币闪电网络 sats）或卡片充值额度自行付费。采用 principal/authenticator 身份机制，动作可归因，权限由角色、授权与支出策略控制。托管 Cloud 控制面为专有，自托管运行时切片在 run402-core 仓库（Apache-2.0），本仓库接口为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、类型化 SDK（Node 22/Deno/Bun/V8 isolates）、MCP 服务器与 OpenClaw skill 共享同一 SDK 内核
- 一次性开通 Postgres、REST API、认证、内容寻址文件存储、静态托管与 serverless 函数
- x402/MPP 微支付结算，含幂等键、回执校验与 PaymentPolicyError 对账路径
- run402 up 支持 JSON/TS 部署清单、本地校验、gateway 评审计划（--check/--plan/--require-plan）

## 适用场景

- 让自主 agent 端到端开通并部署自己的后端，无需人工注册控制台
- 为编码 agent（Claude Code/Cursor 等 MCP 宿主）提供数据库与部署工具
- agent 通过 x402 协议向任意卖家购买服务并留存支付回执
- 在 run402 上托管需要认证、存储与图像生成的小型应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **Run402 is open-source backend infrastructure for AI agents and coding agents** — a backend-as-a-service addressed
> L27: **Use the CLI by default** to provision, deploy, inspect and recover. Use the typed, opinionated SDK when writing p
> L35: |`run402-mcp`|Claude Desktop, Cursor, Cline, Claude Code: core run402 operations as MCP tools|

## 星数曲线

```mermaid
xychart-beta
    title "kychee-com/run402 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-03", "2026-12-18", "2026-12-23"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 25, 25]
```

2026-11-24 24 → 2026-12-23 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6b47df3f3336` · [字段定义](../../DATASET.md)*
