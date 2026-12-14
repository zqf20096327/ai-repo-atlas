# langgraph4j/langgraph4j

⭐ 2,144 · Java · MIT · 推送 2026-12-12 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 组织维护

**Java 生态构建有状态多 Agent 图应用的框架库**

受 Python LangGraph 启发的 Java 库，用于构建有状态的 LLM 多 Agent 应用。核心机制：StateGraph 定义节点与边（支持条件边与循环）、AgentState 共享状态与 reducer 更新策略、编译为可运行的 CompiledGraph，支持 stream/invoke 执行、检查点持久化（提供 MySQL/PostgreSQL/Redis/MongoDB/文件系统等 saver 模块）、PlantUML/Mermaid 图可视化及可嵌入的 Studio Web UI。要求 Java 17+，通过 Maven 依赖引入，与 Langchain4j 和 Spring AI 集成。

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

- 支持循环图与条件边的 StateGraph 执行模型
- Checkpoint 持久化，提供 MySQL/Postgres/Redis/MongoDB 等 saver 模块
- 与 Langchain4j 和 Spring AI 内置集成
- Studio Web UI 可视化检查、运行与调试图

## 适用场景

- 在 Java 项目中构建需要记忆与上下文的多 Agent 工作流
- 构建需要长时运行、可暂停恢复的 Agent 流程（配合 checkpoint）
- 用可视化 Studio 调试和迭代 Agent 图结构
- 在 Spring AI 或 Langchain4j 项目中接入图编排能力

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java is a library for Graph Engineering, designed to build sophisticated AI agentic architectures with
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It
> L45: * **Flexibility:** Integrate with various LLM providers and custom Java logic.

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 20 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2109 --> 2147
    line [2112, 2113, 2117, 2118, 2119, 2123, 2125, 2127, 2129, 2130, 2132, 2133, 2136, 2135, 2136, 2138, 2140, 2143, 2144, 2144]
```

2026-11-15 2,112 → 2026-12-14 2,144（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6570950ca4ee` · [字段定义](../../DATASET.md)*
