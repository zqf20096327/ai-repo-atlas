# langgraph4j/langgraph4j

⭐ 2,135 · Java · MIT · 推送 2026-12-05 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 组织维护

**Java 版 LangGraph：构建有状态多 Agent 应用**

LangGraph4j 是一个 Java 库，用于构建基于 LLM 的有状态、多 Agent 应用。核心机制：StateGraph 定义节点与边，支持循环图、条件路由、共享 AgentState 与 reducer 状态更新、checkpoint 持久化（内存/MySQL/PostgreSQL/Redis/MongoDB/文件等后端）、PlantUML/Mermaid 图可视化，以及可嵌入的 Studio Web UI 用于运行和调试图。通过 Maven 依赖引入，要求 Java 17+，与 Langchain4j 和 Spring AI 框架集成。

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

- 支持循环图与条件边，面向 Agent 控制流
- checkpoint 持久化，提供多种存储后端 saver 模块
- Studio Web UI 可视化运行与调试图
- 与 Langchain4j 和 Spring AI 集成

## 适用场景

- 在 Java 技术栈中构建多 Agent 协作工作流
- 需要可恢复/长期运行的 Agent 流程（checkpoint 持久化）
- 用可视化 Studio 调试复杂图结构
- 在 Spring AI 或 Langchain4j 项目中编排 Agent

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java. A library for building stateful, multi-agents applications with LLMs, built for work with [langc
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 20 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2058 --> 2143
    line [2065, 2094, 2104, 2109, 2110, 2112, 2113, 2117, 2118, 2119, 2123, 2125, 2127, 2129, 2130, 2132, 2133, 2136, 2135, 2135]
```

2026-11-06 2,065 → 2026-12-06 2,135（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2265c327493c` · [字段定义](../../DATASET.md)*
