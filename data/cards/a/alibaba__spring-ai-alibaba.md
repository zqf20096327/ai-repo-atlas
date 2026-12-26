# alibaba/spring-ai-alibaba

⭐ 11,285 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/alibaba/spring-ai-alibaba) · [官网](https://java2ai.com) · 组织维护 · 中文 README

**面向 Java 开发者的 Agentic/工作流/多智能体应用框架**

一个生产就绪的 Java 框架，用于构建 Agentic、工作流与多智能体应用。架构分为 Agent Framework（提供 ReactAgent 与多智能体编排模式）与 Graph Core（状态管理、检查点、流式传输的图运行时），可跳过框架直接用 Graph Core 自定义控制流。核心功能覆盖顺序/并行/路由/循环/监督者编排、上下文工程与记忆、RAG、工具权限与人工审批、检查点恢复、流式输出、多模态与语音 Agent、经 Nacos 的 A2A 与 MCP 集成。发布于 Maven Central，基于 Spring AI 与 Spring Boot 版本体系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReactAgent 与顺序/并行/路由/循环/监督者多智能体编排模式
- Graph Core 提供状态管理、检查点与流式传输，可独立使用
- 检查点支持 PostgreSQL、MySQL、Oracle、MongoDB、Redis、本地文件等存储
- 工具权限策略与人工审批、MCP 工具调用支持

## 适用场景

- 用 Java/Spring 技术栈构建多智能体应用
- 构建需要检查点恢复与人工审批的长时工作流
- 通过 Nacos 连接分布式 Agent 并接入模型与 MCP 工具
- 基于 Graph Core 自定义条件路由与并行分支的图工作流

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10:  A production-ready framework for building Agentic, Workflow, and Multi-agent applications.
> L39: **Agent Framework** provides `ReactAgent` and built-in patterns for composing agents. It runs on **Graph Core**, wh
> L65: * spring-ai-alibaba-agent-framework: A multi-agent framework designed for building intelligent agents with built-in

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/spring-ai-alibaba 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11171 --> 11295
    line [11181, 11187, 11189, 11194, 11199, 11211, 11212, 11219, 11221, 11224, 11226, 11236, 11239, 11243, 11244, 11247, 11256, 11259, 11266, 11270, 11268, 11272, 11275, 11277, 11282, 11284, 11285]
```

2026-11-27 11,181 → 2026-12-26 11,285（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `0bfcf8837a1b` · [字段定义](../../DATASET.md)*
