# langgraph4j/langgraph4j

⭐ 2,148 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 个人维护

**Java 开发者构建有状态多 Agent 图架构的编排库**

受 Python LangGraph 启发的 Java 库，用于以图结构构建有状态的多 Agent 应用：通过 StateGraph 定义节点、普通/条件边与共享 AgentState，支持循环图、检查点持久化（内存/MySQL/Postgres/Redis/MongoDB/文件等 saver）、PlantUML/Mermaid 图可视化、异步与流式执行，并可嵌入 Studio Web UI 调试。要求 Java 17+，经 Maven 依赖引入，与 Langchain4j 和 Spring AI 集成。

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

- 支持循环图与条件边，用于 Agent 控制流
- 检查点持久化，提供 MySQL/Postgres/Redis/MongoDB/文件等 saver
- Studio Web UI 可视化运行与调试图
- 与 Langchain4j 和 Spring AI 集成

## 适用场景

- 在 Java 项目中构建多 Agent 协作工作流
- 长流程 Agent 任务的断点恢复与调试
- 用 Studio 可视化检查 Agent 图结构

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java is a library for Graph Engineering, designed to build sophisticated AI agentic architectures with
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2121 --> 2150
    line [2123, 2125, 2127, 2129, 2130, 2132, 2133, 2136, 2135, 2136, 2138, 2140, 2143, 2144, 2145, 2144, 2147, 2146, 2147, 2146, 2148, 2148]
```

2026-11-26 2,123 → 2026-12-25 2,148（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `df69bc143f07` · [字段定义](../../DATASET.md)*
