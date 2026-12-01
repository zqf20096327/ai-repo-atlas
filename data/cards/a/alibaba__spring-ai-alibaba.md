# alibaba/spring-ai-alibaba

⭐ 11,194 · Java · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/alibaba/spring-ai-alibaba) · [官网](https://java2ai.com) · 组织维护 · 中文 README

**面向 Java 开发者的 Agentic/多智能体应用框架**

基于 Spring AI 与 Spring Boot 构建的 Java 框架，用于开发 Agentic、Workflow 与 Multi-agent 应用。架构上分为 Agent Framework（ReactAgent 与内置编排模式）与 Graph Core（状态管理、检查点、流式执行）。支持多智能体编排（顺序/并行/路由/循环/监督者）、上下文工程与长期记忆、RAG、工具权限与人工审批、检查点恢复、类型化流式事件、多模态与语音 Agent，并通过 Nacos 支持 A2A 与 MCP 集成。检查点可外置到 PostgreSQL、MySQL、Oracle、MongoDB、Redis 及本地文件。通过 Maven Central 发布，配套示例工程与文档。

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

- ReactAgent 与 Graph Core 双层架构：智能体编排与有状态图运行时
- 检查点支持 PostgreSQL/MySQL/Oracle/MongoDB/Redis/本地文件并支持滚动升级迁移
- 多智能体编排模式（顺序、并行、路由、循环、监督者）与 human-in-the-loop 工具审批
- 经 Nacos 连接分布式 Agent（A2A）并集成 MCP 客户端

## 适用场景

- 用 Java 构建多智能体协作与图工作流应用
- 构建需要检查点恢复与人工审批的长时运行智能体工作流
- 搭建实时语音或多模态智能体
- 通过自然语言查询数据库（DataAgent 生态项目）

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10:  A production-ready framework for building Agentic, Workflow, and Multi-agent applications.
> L39: **Agent Framework** provides `ReactAgent` and built-in patterns for composing agents. It runs on **Graph Core**, wh
> L45: - **Multi-agent orchestration** — Compose agents with sequential, parallel, routing, loop, and supervisor patterns.

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/spring-ai-alibaba 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 11047 --> 11207
    line [11079, 11084, 11088, 11091, 11090, 11060, 11115, 11132, 11134, 11139, 11145, 11147, 11151, 11155, 11162, 11165, 11166, 11165, 11166, 11169, 11176, 11181, 11187, 11189, 11194, 11194]
```

2026-10-29 11,079 → 2026-12-01 11,194（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `19de2ecd3b78` · [字段定义](../../DATASET.md)*
