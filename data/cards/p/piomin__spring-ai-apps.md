# piomin/spring-ai-apps

⭐ 38 · Java · 推送 2026-12-09 · [GitHub](https://github.com/piomin/spring-ai-apps) · [官网](https://piotrminkowski.com) · 个人维护

**展示 Spring AI 框架集成的 Spring Boot 示例应用集**

该项目以多个示例模块演示在 Spring Boot 应用中通过 Spring AI 框架集成 AI 能力：spring-ai-mcp 目录提供 MCP 客户端/服务端示例，spring-ai-agent 目录使用 Spring 官方实验性的 Spring AI Agent 构建多智能体（类型化图、子代理、并行执行、检查点、human-in-the-loop），其中 agent-travel 模块以 REST 服务形式提供旅行规划多代理编排。运行前需导出 OpenAI API key，本地通过 Maven Spring Boot 插件运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 客户端/服务端示例，暴露 @Tools 与 Prompts 给其他服务
- Spring AI Agent 多代理旅行规划：analyst/research/advisor 子代理并行执行与用户选择
- 以 REST 接口提供行程规划，配合 H2 内存数据库演示数据

## 适用场景

- 学习如何在 Spring Boot 中接入 Spring AI 与 MCP
- 参考多智能体编排（并行子代理、检查点）的实现方式
- 作为构建 AI 代理 REST 服务的起点

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L10: This project demonstrates the integration of AI capabilities within a Spring Boot application, utilizing the Spring
> L34: The examples are available in the `spring-ai-agent` directory. They are built with Spring AI Agent, an experimental

## 星数曲线

```mermaid
xychart-beta
    title "piomin/spring-ai-apps 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-12-03 39 → 2027-01-01 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `91d037f1225d` · [字段定义](../../DATASET.md)*
