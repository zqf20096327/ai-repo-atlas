# langgraph4j/langgraph4j

⭐ 2,153 · Java · MIT · 推送 2026-12-30 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 个人维护

**Java 版 LangGraph：构建有状态多 Agent 图工作流**

受 Python LangGraph 启发的 Java 库，用于在 Java 生态中构建有状态的 LLM 多 Agent 应用。核心机制：StateGraph 定义节点与边（含条件边、循环）、AgentState 共享状态与 reducer 更新策略、编译后以 invoke/stream 运行；提供检查点持久化（内存/MySQL/Postgres/Redis/MongoDB/文件）、PlantUML/Mermaid 图可视化、以及可嵌入的 Studio Web UI 调试运行。要求 Java 17+，通过 Maven 引入，1.8.x 为 LTS 维护线，1.9.x 为新特性线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持循环图与条件边，面向 Agent 架构的控制流
- 检查点持久化：提供 MySQL/Postgres/Redis/MongoDB/文件等多种 saver 模块
- Studio 可视化 Web UI 用于运行与调试图
- 与 Langchain4j 和 Spring AI 集成

## 适用场景

- 在 Java/Spring 项目中构建有状态多 Agent 应用
- 需要断点恢复或长时间运行的 Agent 工作流
- 用条件路由实现 Agent 的重试与任务交接
- 可视化调试复杂图结构

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java is a library for Graph Engineering, designed to build sophisticated AI agentic architectures with
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It
> L42: * **Cyclical Graphs:** Unlike traditional DAGs, LangGraph4j supports cycles, essential for agent-based architecture

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2130 --> 2155
    line [2132, 2133, 2136, 2135, 2136, 2138, 2140, 2143, 2144, 2145, 2144, 2147, 2146, 2147, 2146, 2148, 2149, 2148, 2149, 2151, 2153]
```

2026-12-02 2,132 → 2026-12-31 2,153（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `86c3879f9182` · [字段定义](../../DATASET.md)*
