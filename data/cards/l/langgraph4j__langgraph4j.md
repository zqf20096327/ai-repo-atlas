# langgraph4j/langgraph4j

⭐ 2,130 · Java · MIT · 推送 2026-11-29 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 个人维护

**Java 版有状态多 Agent 图编排库，受 LangGraph 启发**

面向 Java 生态的 LLM Agent 编排框架：以 StateGraph/AgentState/节点/边为核心抽象，支持环状图、条件路由、共享状态与 reducer、检查点持久化（内存/MySQL/PostgreSQL/Redis/MongoDB/文件系统）、PlantUML/Mermaid 图可视化及可嵌入的 Studio Web UI 调试。提供异步与流式执行 API。需 Java 17+，通过 Maven 引入，可与 Langchain4j 和 Spring AI 集成；1.8.x 为 LTS 分支，1.9.x 含实验特性。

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

- 支持环状图与条件边，面向 Agent 循环控制流
- Checkpoint 持久化多后端（MySQL/PostgreSQL/Redis/MongoDB/文件）
- 可嵌入 Studio Web UI 可视化运行与调试图
- 与 Langchain4j、Spring AI 内置集成

## 适用场景

- 在 Java/Spring 项目中构建有状态的多 Agent 工作流
- 需要断点恢复与长时运行的任务编排
- 用可视化 Studio 调试和检查图执行流程

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java. A library for building stateful, multi-agents applications with LLMs, built for work with [langc
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It
> L45: * **Flexibility:** Integrate with various LLM providers and custom Java logic.

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2059 --> 2136
    line [2069, 2072, 2074, 2073, 2075, 2077, 2065, 2094, 2104, 2109, 2110, 2112, 2113, 2117, 2118, 2119, 2123, 2125, 2127, 2129, 2130]
```

2026-10-28 2,069 → 2026-11-30 2,130（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5ac1a27a415e` · [字段定义](../../DATASET.md)*
