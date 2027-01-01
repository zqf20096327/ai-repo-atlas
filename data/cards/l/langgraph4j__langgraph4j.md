# langgraph4j/langgraph4j

⭐ 2,155 · Java · MIT · 推送 2026-12-30 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 个人维护

**Java 版 LangGraph：构建有状态多 Agent 图工作流**

LangGraph4j 是 Java 生态的库，用于以图方式构建有状态的 LLM 多 Agent 应用。核心机制：StateGraph 定义节点/边与共享 AgentState，支持循环图、条件边、异步与流式执行；Checkpoints 提供状态持久化与恢复（含 MySQL/Postgres/Redis/MongoDB/文件等 saver 模块）；可用 PlantUML/Mermaid 可视化，并提供 Studio Web UI 调试图。与 Langchain4j、Spring AI 集成，通过 Maven 依赖引入，要求 Java 17+。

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

- 支持循环图与条件边的有状态执行模型
- Checkpoint 持久化与恢复，提供多种存储后端 saver
- PlantUML/Mermaid 图可视化与 Studio 可视化调试 UI
- 与 Langchain4j 和 Spring AI 内置集成

## 适用场景

- 在 Java/Spring 项目中构建多 Agent 协作流程
- 需要检查点恢复的长时运行 Agent 工作流
- 用条件路由实现动态控制流的 Agent 编排
- 可视化调试和迭代图结构

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java is a library for Graph Engineering, designed to build sophisticated AI agentic architectures with
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It
> L45: * **Flexibility:** Integrate with various LLM providers and custom Java logic.

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2131 --> 2157
    line [2133, 2136, 2135, 2136, 2138, 2140, 2143, 2144, 2145, 2144, 2147, 2146, 2147, 2146, 2148, 2149, 2148, 2149, 2151, 2153, 2155]
```

2026-12-03 2,133 → 2027-01-01 2,155（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `11d899b76bec` · [字段定义](../../DATASET.md)*
