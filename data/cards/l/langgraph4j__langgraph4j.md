# langgraph4j/langgraph4j

⭐ 2,145 · Java · MIT · 推送 2026-12-15 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 组织维护

**Java 版有状态多智能体图编排库，兼容 Langchain4j 与 Spring AI**

受 Python LangGraph 启发的 Java 库，用 StateGraph 定义节点、边与共享 AgentState 来构建有状态、支持循环的智能体工作流。核心机制包括状态 reducer 通道、条件边控制流、compile 后的不可变可运行图、Checkpoints 持久化（内存/MySQL/Postgres/Redis/MongoDB/文件等 saver 模块）、PlantUML/Mermaid 图可视化及可嵌入的 Studio Web UI 调试界面。提供异步与流式执行（stream/invoke），需 Java 17+，通过 Maven Central 发布，另提供 1.8.x LTS 分支。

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

- 支持循环图与条件边的有状态智能体编排
- Checkpoints 持久化：内存、MySQL、Postgres、Redis、MongoDB、文件 saver
- PlantUML/Mermaid 图可视化与可嵌入 Studio Web UI
- 内置 Langchain4j 与 Spring AI 集成

## 适用场景

- 在 Java/Spring 项目中构建多智能体协作工作流
- 长时运行的智能体流程需要断点恢复与持久化
- 用 Studio 可视化调试复杂图执行流程

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java is a library for Graph Engineering, designed to build sophisticated AI agentic architectures with
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It
> L35: At its core, LangGraph4j allows you to define cyclical graphs where different components (agents, tools, or custom 

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 2109 --> 2148
    line [2112, 2113, 2117, 2118, 2119, 2123, 2125, 2127, 2129, 2130, 2132, 2133, 2136, 2135, 2136, 2138, 2140, 2143, 2144, 2145]
```

2026-11-17 2,112 → 2026-12-16 2,145（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `491743d1f40d` · [字段定义](../../DATASET.md)*
