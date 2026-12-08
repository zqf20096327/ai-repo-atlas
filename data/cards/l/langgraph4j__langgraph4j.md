# langgraph4j/langgraph4j

⭐ 2,138 · Java · MIT · 推送 2026-12-07 · [GitHub](https://github.com/langgraph4j/langgraph4j) · [官网](https://langgraph4j.github.io/langgraph4j/) · 个人维护

**Java 生态的多智能体有状态图编排库**

面向 Java 开发者的 LLM 多智能体应用构建库：通过 StateGraph 定义有状态、支持环路的图结构，节点执行计算并经 reducer 更新共享 AgentState，条件边决定动态控制流。提供检查点持久化（内存/MySQL/PostgreSQL/Redis/MongoDB/文件）、PlantUML/Mermaid 图可视化、异步与流式执行，以及可嵌入的 Studio Web UI 调试图。与 Langchain4j 和 Spring AI 集成，经 Maven Central 分发，要求 Java 17+。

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

- 支持环路与条件边的有状态图执行模型
- Checkpoint 持久化含 MySQL/PostgreSQL/Redis/MongoDB 等后端 saver 模块
- PlantUML/Mermaid 图可视化与 Studio Web UI 调试
- 内置 Langchain4j 与 Spring AI 集成

## 适用场景

- 在 Java 项目中构建需要记忆与任务交接的多智能体应用
- 为长时间运行的可恢复 agent 工作流接入检查点持久化
- 用 Studio 可视化运行和调试 agent 图结构

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: LangGraph for Java is a library for Graph Engineering, designed to build sophisticated AI agentic architectures with
> L33: LangGraph4j is a Java library for building stateful, multi-agent applications with Large Language Models (LLMs). It

## 星数曲线

```mermaid
xychart-beta
    title "langgraph4j/langgraph4j 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2090 --> 2140
    line [2094, 2104, 2109, 2110, 2112, 2113, 2117, 2118, 2119, 2123, 2125, 2127, 2129, 2130, 2132, 2133, 2136, 2135, 2136, 2136]
```

2026-11-08 2,094 → 2026-12-08 2,136（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1db8d81a9c52` · [字段定义](../../DATASET.md)*
