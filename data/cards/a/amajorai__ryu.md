# amajorai/ryu

⭐ 47 · HTML · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/amajorai/ryu) · [官网](https://ryuhq.com) · 组织维护

**AI agent 的部署运行与管控平台：托管运行、接入工具并监控**

面向已拥有或正在构建 agent 的开发者，提供 agent 生产化运行所需的集成层：托管运行环境（Ryu Cloud）、可自托管的 Core 与 Gateway、CLI 与桌面端。用户可带入现有 agent 或 harness 及自选模型，通过 Gateway 控制路由、预算、审批与审计，经插件、SDK、MCP 服务器连接工具与工作流，并监控每次运行。采用 open core 分层许可，pre-1.0 阶段接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Core/Gateway 可自托管，无需 Ryu 账号或控制面服务
- Gateway 提供路由、预算、审批与审计控制
- 支持接入自有 agent、模型、工具、MCP 服务器与插件
- 提供 Desktop、Web、CLI、mobile 多端访问

## 适用场景

- 把已有 agent 部署到生产环境并做权限与预算管控
- 自托管运行 agent，不依赖托管控制面
- 通过插件和 SDK 给 agent 扩展工具能力
- 集中监控每次 agent 运行

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A managed AI deployment platform: we deploy and run your AI agents in the cloud, so you don't have to maintain anyt
> L29: - **Stay in control**: routing, budgets, approvals, and audit through the Gateway.

## 星数曲线

```mermaid
xychart-beta
    title "amajorai/ryu 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-28", "2026-12-01"]
    y-axis "stars" 41 --> 48
    line [43, 44, 42, 44, 45, 47, 47]
```

2026-10-29 43 → 2026-12-01 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `38243a44afc4` · [字段定义](../../DATASET.md)*
