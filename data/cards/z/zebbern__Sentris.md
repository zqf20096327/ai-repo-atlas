# zebbern/Sentris

⭐ 10 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/zebbern/Sentris) · 个人维护

**安全团队用可视化编排平台自动执行安全工作流**

开源安全工作流编排平台，提供可视化 DSL 与运行时，用于构建、执行和监控自动化安全工作流。核心机制包括基于 Temporal.io 的持久可恢复执行、一次性容器的隔离运行时、SSE 遥测流、拖拽式无代码构建器，以及带类型化可审计动作的 Operator 会话与工作流级 AI Agent。集成 Nuclei、Subfinder、Trivy 等安全工具，支持 CRON 调度、REST API 触发与 MCP 服务器接入。提供 Docker 自托管与开发环境部署路径，声明仍处于活跃开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Temporal.io 的持久、可恢复工作流执行
- 集成 Nuclei/Subfinder/Trivy 等多类安全工具
- MCP 集成：工作流可按运行范围暴露工具给 AI Agent
- 模板库支持 bug bounty 侦察等场景的一键部署

## 适用场景

- 自动化 bug bounty 资产侦察与子域接管分诊
- 定时执行安全态势与合规监测任务
- 集中分诊多次运行产生的安全发现并管理工单

## 场景标签

`工作流自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L7: Sentris Flow provides a visual DSL and runtime for building, executing, and monitoring automated security workflows.
> L15: - **Durable AI operations** through Operator sessions and workflow-scoped agents with typed, auditable actions.
> L111: - **Run-scoped capabilities**: Workflows select the servers and tools exposed to an AI Agent for that immutable ru

## 星数曲线

```mermaid
xychart-beta
    title "zebbern/Sentris 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f48439e3ad64` · [字段定义](../../DATASET.md)*
