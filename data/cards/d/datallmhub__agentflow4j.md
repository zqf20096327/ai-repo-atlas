# datallmhub/agentflow4j

⭐ 146 · Java · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/datallmhub/agentflow4j) · [官网](https://datallmhub.github.io/agentflow4j/) · 组织维护

**Java 多智能体工作流框架：编排、治理与人审一体化**

基于 Spring AI 的 Java 框架，运行在用户自己的 Spring Boot 应用内，无需独立部署服务端。开发者将 Agent 连接成图，运行时提供崩溃后从检查点恢复、敏感节点暂停等待人工审批、按 Agent 限制工具调用、按成本预算中止运行等能力。提供 Squad 与 Graph 两级 API 编排工作流，检查点支持 JDBC 与 Redis，观测通过 Micrometer 与结构化运行日志实现。需要 Java 17+，1.0 起核心模块 API 承诺稳定。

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

- 检查点（JDBC/Redis）支持崩溃后从上次节点恢复运行
- ToolPolicy/StatePolicy/BudgetPolicy 三类治理策略内建
- ApprovalGate 在敏感节点暂停运行，审批后可跨重启恢复
- MCP 服务器暴露的工具同样受 ToolPolicy 约束

## 适用场景

- 为客服工单分诊构建多 Agent 协作流程并加人工审批
- 对 Agent 可调用的工具与花费预算做治理限制
- 需要长时任务在进程重启后继续执行的场景

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentFlow4J is a Java framework for building AI agents and running them as multi-agent workflows on top of Spring A
> L13: It runs inside your Spring Boot application. There is no separate server to deploy or operate.

## 星数曲线

```mermaid
xychart-beta
    title "datallmhub/agentflow4j 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 41 --> 155
    line [50, 51, 145, 146, 146]
```

2026-11-22 50 → 2026-12-08 146（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4134c4805fc0` · [字段定义](../../DATASET.md)*
