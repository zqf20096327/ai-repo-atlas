# quarkiverse/quarkus-flow

⭐ 127 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/quarkiverse/quarkus-flow) · [官网](https://docs.quarkiverse.io/quarkus-flow/dev) · 组织维护

**给 Quarkus 开发者的 OpenWorkflow 工作流引擎，可编排 Agentic AI**

基于 Open Workflow Specification（CNCF 沙箱项目）的 Quarkus 工作流引擎，以 Quarkus 扩展形式提供，用 Java DSL 或 YAML/JSON 定义工作流，支持 CDI 注入、原生编译。提供持久化（JPA/MVStore/Infinispan）、消息（Kafka/AMQP）、调度、Kubernetes 租约协调等模块，模块分 Stable 与 Preview 两级。通过 LangChain4j 集成把 AI agent 作为工作流任务编排，支持注解生成工作流与 human-in-the-loop。另有预构建 Docker runner 供无需写代码的快速体验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 符合 Open Workflow Specification 的 fluent Java DSL 与 YAML/JSON 定义
- LangChain4j 集成：Java DSL 调用、注解生成工作流、混合三种方式
- 多种持久化后端与 Kafka/AMQP 消息集成，支持 Kubernetes 上的持久化工作流
- 预构建 Docker runner 快速启动，支持 PostgreSQL HA 与消息生产变体

## 适用场景

- 在 Quarkus 应用中执行经典工作流编排
- 将 LangChain4j agent 作为任务编排进带循环与人工审批的流程
- 在 Kubernetes 环境运行持久化、可调度的长时工作流

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Quarkus Flow** is a lightweight, low-dependency, production-grade workflow engine for Quarkus, built on the Open 
> L27: * 🤝 **Agentic AI ready**: orchestrate LangChain4j agents as workflow **tasks** (with loops + human-in-the-loop)

## 星数曲线

```mermaid
xychart-beta
    title "quarkiverse/quarkus-flow 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-18", "2026-12-02", "2026-12-05"]
    y-axis "stars" 121 --> 128
    line [122, 124, 125, 126, 127, 127]
```

2026-11-02 122 → 2026-12-05 127（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c075c534a3bc` · [字段定义](../../DATASET.md)*
