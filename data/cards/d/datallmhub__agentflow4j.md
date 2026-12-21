# datallmhub/agentflow4j

⭐ 147 · Java · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/datallmhub/agentflow4j) · [官网](https://datallmhub.github.io/agentflow4j/) · 组织维护

**Java 多 Agent 工作流框架：构建 AI agents 并治理其运行**

基于 Spring AI 的 Java 框架，用于构建 AI agent 并以多 agent 工作流方式在 Spring Boot 应用内运行，无需单独部署服务。运行时内置：JDBC/Redis 检查点支持崩溃后恢复、敏感节点的人工审批暂停、按 agent 的工具调用策略、按成本预算中止执行。提供 Squad 与 Graph 两级 API，支持并行分支、失败重试路由、MCP 工具、Micrometer 可观测性与流式事件，另含 OpenHands 编码任务节点与 11 个可本地运行的 Cookbook 示例。要求 Java 17+，1.0 起 core 公共 API 稳定。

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

- 检查点（JDBC/Redis）支持运行在重启后恢复
- ToolPolicy/StatePolicy/BudgetPolicy 治理工具、状态与花费
- ApprovalGate 在敏感节点前暂停等待人工审批
- Squad 与 Graph 两级工作流 API，支持并行分支与循环

## 适用场景

- 在 Spring Boot 应用中构建多 agent 工作流
- 对 agent 可调用的工具和预算设置治理规则
- 在敏感步骤（如退款）前加入人工审批环节
- 需要崩溃后从检查点恢复的长时运行工作流

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentFlow4J is a Java framework for building AI agents and running them as multi-agent workflows on top of Spring A
> L13: It runs inside your Spring Boot application. There is no separate server to deploy or operate.

## 星数曲线

```mermaid
xychart-beta
    title "datallmhub/agentflow4j 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-06", "2026-12-07", "2026-12-19", "2026-12-21"]
    y-axis "stars" 41 --> 156
    line [50, 51, 145, 146, 147, 147]
```

2026-11-22 50 → 2026-12-21 147（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `419bf5bae515` · [字段定义](../../DATASET.md)*
