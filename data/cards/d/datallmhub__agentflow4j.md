# datallmhub/agentflow4j

⭐ 145 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/datallmhub/agentflow4j) · [官网](https://datallmhub.github.io/agentflow4j/) · 组织维护

**JVM 上的受治理多智能体框架与运行时**

面向 Java 团队的多智能体框架与运行时，基于 Spring AI 构建，要求 Java 17+。提供 AgentGraph/CoordinatorAgent/ParallelAgent 编排、ToolPolicy/StatePolicy/BudgetPolicy/ApprovalGate 治理组件、JDBC/Redis 检查点的持久化执行、失败分类与重试路由，以及 Micrometer 观测。提供 Squad 与 Graph 两级 API，1.0 起核心模块 API 冻结至 2.0。Maven Central 发布，Apache 2.0 许可，非官方 Spring 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 治理机制：工具策略、状态策略、预算上限、人工审批门
- JDBC/Redis 检查点存储，崩溃后可从检查点恢复运行
- MCP 工具纳入 ToolPolicy 治理并保留审计轨迹
- Squad（动态路由）与 Graph（显式流程）两级 API

## 适用场景

- 需要人工审批敏感操作的多智能体业务流程
- 跨重启仍可恢复执行的长时间 agent 工作流
- 为 agent 的工具调用和 LLM 支出设置上限与审计

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: AF4J is a framework and runtime for governed, stateful multi-agent systems on the JVM.
> L69: Two API levels: **Squad API** for dynamic routing with minimal setup, **Graph API** for explicit flows, loops and f

## 星数曲线

```mermaid
xychart-beta
    title "datallmhub/agentflow4j 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-06"]
    y-axis "stars" 41 --> 154
    line [50, 51, 145]
```

2026-11-22 50 → 2026-12-06 145（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `eb9c84f928e9` · [字段定义](../../DATASET.md)*
