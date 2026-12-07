# datallmhub/agentflow4j

⭐ 146 · Java · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/datallmhub/agentflow4j) · [官网](https://datallmhub.github.io/agentflow4j/) · 组织维护

**JVM 上的受治理多 Agent 工作流框架与运行时**

基于 Spring AI 的 Java 框架，运行在 Spring Boot 应用内，无需单独部署服务器。用户以图结构描述多 Agent 工作流，运行时提供检查点恢复（JDBC/Redis）、人工审批门、工具调用策略、预算控制和并行分支等治理能力；提供 Squad 与 Graph 两级 API，1.0 起 core 模块 API 稳定。支持 Micrometer 可观测与 MCP 工具接入，面向需要在生产环境对 Agent 执行施加治理规则的 Java 开发团队。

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

- 检查点（JDBC/Redis）实现崩溃后从上次断点恢复运行
- ToolPolicy/StatePolicy/BudgetPolicy/ApprovalGate 组成的治理机制
- 人工审批：运行在敏感节点前暂停，审批后恢复（含 Slack 异步审批配方）
- 支持 Mistral、OpenAI、Claude、Gemini、Ollama 配置切换与 MCP 工具

## 适用场景

- 为生产环境的多 Agent 工作流添加审批与预算控制
- 客户支持工单分诊等多 Agent 流程编排
- 需要崩溃恢复的长时运行 Agent 任务

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: AgentFlow4J is a Java framework for running multi-agent workflows on top of Spring AI. You describe the workflow as
> L13: It runs inside your Spring Boot application. There is no separate server to deploy or operate.
> L69: You need Java 17 or later, Spring Boot 4.2 and Spring AI 2.1. On Spring Boot 3.5 with Spring AI 1.0 or 1.1, use AF4

## 星数曲线

```mermaid
xychart-beta
    title "datallmhub/agentflow4j 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-06", "2026-12-07"]
    y-axis "stars" 41 --> 155
    line [50, 51, 145, 146]
```

2026-11-22 50 → 2026-12-07 146（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `67d37e8fd920` · [字段定义](../../DATASET.md)*
