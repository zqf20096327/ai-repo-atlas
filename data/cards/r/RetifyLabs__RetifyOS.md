# RetifyLabs/RetifyOS

⭐ 25 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/RetifyLabs/RetifyOS) · [官网](https://retifyos.org) · 组织维护

**面向开发者的安全 AI agent 运行时：持久记忆、受限工具与隔离签名**

以 TypeScript 实现的开源 AI agent 运行时，核心机制是把'智能'与'执行'分离：模型经 OpenAI 兼容端点路由（含本地模型），提出 TradeIntent 但不接触签名材料；确定性控制面负责策略检查、交易模拟与精确交易审批；隔离签名进程持有加密密钥库并消费一次性授权信封。SQLite 提供持久会话、任务队列与 cron 调度，工具经能力检查并可通过 MCP 暴露。MIT 许可自托管，另提供预购的托管云版本。实盘交易默认关闭，需三重显式开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 隔离签名进程：模型不接触签名材料，授权信封一次性且防重放
- SQLite 持久化：会话、任务队列、cron 调度，重启后可恢复
- 能力感知工具注册表，同一注册表支撑 agent 循环与 MCP 服务
- 模型路由覆盖 OpenAI 兼容端点，含自托管模型

## 适用场景

- 部署需要在重启后恢复运行状态的 AI agent
- 需要策略约束与人工审批才能签署链上交易
- 通过 MCP 向客户端暴露受能力限制的工具集

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An open-source runtime for AI agents with durable memory, scoped tools and isolated signing.**
> L36: |**Model choice**|Route requests to hosted or local OpenAI-compatible models without changing the tool definitions.

## 星数曲线

```mermaid
xychart-beta
    title "RetifyLabs/RetifyOS 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-27 25 → 2026-12-28 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `609f2eade27e` · [字段定义](../../DATASET.md)*
