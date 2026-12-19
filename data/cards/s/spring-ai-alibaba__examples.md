# spring-ai-alibaba/examples

⭐ 2,950 · Java · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/spring-ai-alibaba/examples) · [官网](https://java2ai.com) · 组织维护 · 中文 README

**Java 开发者的 Spring AI Alibaba 框架用法示例集**

包含 16 个基于 Spring AI Alibaba 2.1.0.1 正式版的 Maven 示例项目，覆盖 Agent Framework、Graph Core、AgentScope、RAG 和多模态应用，另有 AgentScope 2.x 预览示例（多智能体交接、图编排、Durable 任务恢复，需单独构建）。各模块以 mvn spring-boot:run 启动，需配置 DashScope/OpenAI/DeepSeek 等模型的 API Key 环境变量；RAG、MCP、向量库相关示例需先启动对应中间件或容器。面向学习与接入该框架的 Java 开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个 Maven 示例项目，覆盖 Agent、Graph、RAG 与多模态
- AgentScope 2.x 预览示例展示多智能体交接与 Durable 任务恢复
- 提供 Quickstart Matrix：模块、启动命令、所需服务与环境变量一览
- 维护常用配置键速查表与启动故障排查指引

## 适用场景

- 作为 Java 开发者入门 Spring AI Alibaba 各项能力的起点
- 参照示例搭建 Agent、RAG 或多模态应用
- 排查示例启动时的环境变量与依赖服务问题

## 场景标签

`Agent 框架` `多智能体` `RAG` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L13: 此仓库中包含许多 Example 模块项目来介绍 Spring AI 和 Spring AI Alibaba 从基础到高级的各种用法和 AI 项目的最佳实践。
> L17: 框架示例包含 16 个使用 Spring AI Alibaba 2.1.0.1 正式版的 Maven 项目，覆盖 Agent Framework、Graph Core、AgentScope、RAG 和多模态应用。
> L29: |spring-ai-alibaba-helloworld|basic chat and advisor examples|`mvn -pl spring-ai-alibaba-helloworld spring-boot:run

## 星数曲线

```mermaid
xychart-beta
    title "spring-ai-alibaba/examples 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2931 --> 2951
    line [2932, 2933, 2932, 2934, 2936, 2937, 2939, 2941, 2940, 2942, 2943, 2944, 2945, 2946, 2949, 2950, 2950]
```

2026-11-20 2,932 → 2026-12-19 2,950（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `258d905a7fb6` · [字段定义](../../DATASET.md)*
